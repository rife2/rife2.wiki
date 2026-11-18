A RIFE2 site can also run inside your own application, in the same process,
without a servlet container and without a socket. Your application passes the
requests that it receives to the site, from a web view of its own for
instance, and gets the responses back. This is exactly what you need for an app
with a web view on a phone or on a desktop, and it's also useful for a command
line tool that renders pages, a serverless function, or a test that wants to go
through the real request handling.

> **NOTE:** the site runner is available as of RIFE2 v1.11.

## Starting a site

`SiteRunner` is set up like `Server`, but instead of a port to listen on, you
give it the origin that your site is reached at. That can be a custom scheme
without a port, which is what web views use for the content that an app
provides itself:

```java
var runner = new SiteRunner()
    .scheme("myapp")
    .serverName("app")
    .start(new MySite());

runner.getServerRootUrl(); // myapp://app
```

> **TIP** : You can find a [complete example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSiteRunner.java)
> in the RIFE2 GitHub repository.

The URLs that your site builds will use that origin. You can also set
`serverPort(int)` and `contextPath(String)` when you need them, and
`properties()` gives you the [hierarchical properties](Hierarchical-Properties)
that the site is set up with. If you already have properties of your own, you
can pass them to `new SiteRunner(properties)`.

Several site runners can run side by side, but keep in mind that the
`RifeConfig` engine settings are shared by all the sites of a process. The
proxy root URL doesn't apply to a site runner, since you configure its scheme
and server name directly.

`stop()` shuts the site down, closes the detached event streams that are still
open and forgets the sessions. Schedulers and datasources belong to the whole
process, so when your application ends, you have to call
`Scheduler.stopAllActiveSchedulers()` and `Datasource.closeAllActiveDatasources()`
yourself.

## Handling requests

A simple `GET` only needs the path and its raw query string. For anything
else, you describe the request with `SiteRequest` and pass it along:

```java
var response = runner.handle("/greet?lang=fr");
response.getStatus();  // 200
response.getText();    // the page

response = runner.handle("/login", new SiteRequest(RequestMethod.POST)
    .header("Content-Type", "application/x-www-form-urlencoded")
    .bodyAsBytes(body));
```

Every request method is supported. Headers can have several values and their
names aren't case-sensitive, and the body can be provided as text, as bytes or
as a stream.

RIFE2 parses the parameters itself, in the same way as for a deployed site:
from the query string, from the urlencoded bodies of `POST`, `PUT` and `PATCH`
requests, and from multipart bodies with the usual upload limits. Like with
Jetty, a request with a malformed escape such as `%zz` is answered with 400,
and so is one with a urlencoded body that's larger than 200000 bytes or that has
more than 1000 parameter names. You can change these limits with
`maxFormContentSize(int)` and `maxFormParameters(int)`. A multipart body that
can't be read is answered with 400 too, and an uploaded file that's too large
with 413 when you made that an exception with
`RifeConfig.engine().setFileUploadSizeException(true)`.

The cookies are taken from the `Cookie` header and the locales from
`Accept-Language`. A request can only be handled once.

There's no servlet request or response behind a site that's run like this, so
`getHttpServletRequest()` and `getHttpServletResponse()` return `null`, as they
already do during [out-of-container testing](Out-of-container-Testing).

`SiteResponse` gives you the status, the headers and the content.
`getHttpHeaders()` provides the headers as they would go over HTTP, with a
`Set-Cookie` header for each cookie, attributes included. Redirects, `HEAD`
requests, the exception route, the error page and gzip compression all behave
like they do in a deployed site. Without a listener, the response also has a
`Content-Length`, for `HEAD` requests too. With a listener, only the static files
and the elements that set one themselves have it, since the headers are given
before the content is known.

### Requests that the site doesn't handle

When no route handles a request and no static file is served for it, the
response has the status 404 and `isHandled()` returns `false`, so that your
application can still answer the request itself. When an element sends a 404
itself, `isHandled()` remains `true`.

## Streaming responses

A response is kept in memory by default. For large downloads and event
streams, you can receive it while it's being written with a
`SiteResponseListener` instead:

```java
var request = new SiteRequest();
runner.handle("/download", request, new SiteResponseListener() {
    public void committed(SiteResponse response) {
        // the status and the headers, once, before any content
    }

    public void content(byte[] bytes, int offset, int length) {
        // the content while it's being written
    }

    public void completed() {
        // the response ended
    }

    public void failed(Throwable exception) {
        // the response failed
    }

    public void cancelled() {
        // the request was cancelled, this is optional
    }
});
```

The content reaches your listener like it reaches a browser through a servlet
container. It's collected until the site flushes it or until there's 32 KB of
it, so that a page arrives in a few calls instead of one for each part of its
template. An event stream is flushed after each event, which means that every
event still reaches your listener right away. The response is however
committed as soon as content is written to its output stream, like with a
container that has no buffer, so you have to set the status and the headers
before writing to `c.outputStream()` yourself.

A response always ends with exactly one call to `completed`, `failed` or
`cancelled`, and no other call comes after it. That's where you can let go of
what you set up for the response, a native context for instance.

With a listener, the failures of the site go to `failed`, and so do the
requests that still arrive after the runner was stopped. `handle` then only
throws for a mistake in how it's called, like a request that was already
handled or a runner that wasn't started, and your listener then isn't called at
all. Like with a servlet container, a session can't be started anymore once the
headers have reached your listener, since its cookie can't be sent then.

A [detached event stream](Server-Sent-Events#broadcasting-to-many-clients)
stays open after `handle` has returned. Its events reach the listener from the
threads that send them, and `completed` is called when the connection is
closed. When you're not interested anymore, because the web view stopped
loading for instance, you can call `request.cancel()` from any thread. This
closes the event stream, makes anything that the element still writes fail
like it does on a closed connection, and makes sure that no new listener call
starts. A call that was already under way on another thread will still finish,
and `cancelled` is called once it has.

Without a listener, a detached event stream is closed as soon as its element
returns, and the response holds the events that were sent up to that point.

## Static files

The site runner can also serve the files that your application ships, from a
directory or from the classpath, which in a native image means its embedded
resources:

```java
var runner = new SiteRunner()
    .scheme("myapp")
    .serverName("app")
    .staticUberJarResourceBase("webapp")
    .start(new MySite());
```

Like with `Server`, there's one static resource base, so
`staticResourceBase(String)` and `staticUberJarResourceBase(String)` replace
each other. Static files are served for the `GET` and `HEAD` requests that no
route handles, and for the ones that end with a
[pass-through suffix](Static-Resources-Bld). The content types come from the
extension, conditional requests get `304 Not Modified` when the file hasn't
changed, and byte ranges are supported, which web views use for
media. Paths can't leave the static base, not even through symbolic links, and
`WEB-INF` and `META-INF` stay private like with a servlet container. The
`META-INF/resources` directory of web jars is always searched as well, even
without a static base.

## Sessions and cookies

Sessions are kept in memory and identified with a session cookie, like with a
servlet container. `sessionTimeout(int)` sets after how many seconds a
session that isn't used will expire. Unlike a servlet container, a session
isn't identified by a `;jsessionid=` path parameter unless you enable it with
`sessionUrlParameters(true)`, since such a link can put someone in another
person's session.

A custom scheme isn't `https`, so its requests aren't secure, and a cookie jar
or a web view will drop the cookies that are marked as secure. When your scheme
can only be reached from within your application, `secure(true)` makes its
requests secure.

A web view app needs a cookie jar. `WKWebView` on iOS doesn't keep any cookies
for a custom scheme, so without a jar, every request would start a new session.
Whether other web views keep them depends on the platform, so make sure to check
that for yours.

A `SiteCookieJar` acts as the browser: it keeps the cookies that the responses
set and adds them to the requests they apply to, by host, domain, path, expiry
and secure flag. The cookies then never reach the web view, so scripts don't
see them: `document.cookie` stays empty, and a cookie that a script sets never
reaches the site, since the jar replaces the `Cookie` header that a request
came with. Like a browser, it leaves out a cookie that's `SameSite=Strict`
when another site made the request, a frame of it inside a page for
instance, and also a `Lax` one, or one without `SameSite`, unless that
request opens a page without changing something: a `POST`, or what a
script or a frame of that site asks for, gets neither. It knows that from the
`Sec-Fetch-Site` header, or else from `Origin`. A web view inside an app
usually only sends `Origin`, and only with a post, so a `GET` that another
site's frame makes, of an image or a script, still gets them: the CSRF
tokens of your site are what keeps it safe. An `Origin` of `null` is another
site's, which is what a sandboxed frame sends, but also what a page sends
on its own posts when its referrer policy is `no-referrer`; inside an app,
`same-origin` or `strict-origin` keeps those cookies. A jar is also what
you need when your application talks to the site without a web view.

With a `SiteCookieStore`, the cookies that have an expiry also survive a restart
of your application, which is useful for a remembered login for instance.
`SiteCookieFileStore` keeps them in a file, which it replaces as a whole so that
it's never left half written. These cookies can be credentials, so the file
belongs in storage that your application protects:

```java
var store = new SiteCookieFileStore(new File(dataDirectory, "cookies"));
var jar = new SiteCookieJar(store);

var runner = new SiteRunner()
    .cookieJar(jar)
    .start(new MySite());
```

You can also implement `SiteCookieStore` yourself, to keep the cookies in the
keychain of your platform for instance. On iOS, parts of `java.nio.file` bring a
disk space call into your app, which Apple then wants a reason for in its
privacy manifest. `SiteCookieFileStore` only uses `java.io` for that reason.

## Threads

Requests can be handled from any number of threads at the same time. A request
runs on the thread that calls `handle`, which works well with native libraries
that are called from threads that your application attaches, and with virtual
threads. The only thread that a request can start is a short one that now and
then purges the [continuations](Continuations) that expired. Once a request has
been handled, its thread doesn't keep a continuation active anymore.

## Native image

A site that's run like this can be compiled into a native library or
executable with [GraalVM Native Image](GraalVM-Native-Image). Its classpath
needs the RIFE2 jar and `jakarta.servlet-api`, but neither Jetty nor Tomcat.
Templates have to be precompiled and continuations instrumented ahead of time,
as described on that page.

The site runner API is plain Java. To call it from a web view, an application
needs C functions that wrap `handle`, with callbacks for the listener, and code
on the side of the web view that calls them. RIFE2 has the C functions in
`rife.nativeapp`, which native-image only exports when it builds a shared
library. Its `NativeApp` starts the site that `META-INF/services/rife.engine.Site`
names, or that a `rife.nativeapp.SiteProvider` named in the same way makes,
and gives it the platform, the directories and the address that the app has
for it as `rife.nativeapp.*` properties, which
[rife2-native-app](https://github.com/rife2/rife2-native-app#the-site) lists.
A template includes `<!--v context:nativeAppScript/-->` in its `<head>` for the
script that the pages need inside an app.

The side of the web view is in
[rife2-native-app](https://github.com/rife2/rife2-native-app): a Swift package
for iOS, macOS and visionOS apps, the classes for Android apps, and a bld extension that
builds the native library and checks that it answers like the JVM.

### Bridging a web view yourself

A bridge of your own isn't large, a few hundred lines for both sides, but a few
things are easy to get wrong:

* Give each request an id and keep the `SiteRequest` in a map, so that the web
  view can cancel it. Remove it when the listener gets its final call, or right
  after `handle` returns when `isDetached()` of the response is `false`.
* Let go of the context that your callbacks use only in `completed`, `failed`
  or `cancelled`, since no other call comes after those.
* Catch what `handle` throws. An exception that leaves a C entry point ends
  your app, even when it's only a mistake in how `handle` was called.
* The bytes of `content` are only valid during the call, so pin or copy them
  before they cross into native code.
* Attach each thread that calls into the native library to its isolate.
* Never call back into a task that the web view has stopped, since a call that
  was under way still finishes after `cancel()`. On iOS, WebKit raises an
  exception for that, which ends your app.
* Read the body of a request from wherever your platform puts it. On iOS, that's
  `httpBody` or `httpBodyStream`.
* Use `getSingleValueHttpHeaders()` for the response headers, since iOS and
  Android both take one value per name. The cookies are kept by the cookie jar.

Nothing in the site runner depends on a home or working directory. Uploaded
files are written to the file upload path of the engine configuration, which is
inside the temporary directory by default and is worth setting to a directory
that your application owns:

```java
RifeConfig.engine().setFileUploadPath(dataDirectory + "/uploads");
```

An uploaded file is otherwise only deleted when the JVM exits, which an app on a
phone rarely does. So close the `UploadedFile` once you're done with it, and the
site runner removes the uploads that an earlier run left in a file upload path of
your own when it starts.

## Long-running applications

A site that runs inside your application usually has a single user, in a
process that lives for a long time and that can be suspended for hours.
[Continuations](Continuations) expire after twenty minutes by default, which
you'll probably want to raise when a paused flow should survive your
application being in the background:

```java
RifeConfig.engine().setContinuationDuration(24 * 60 * 60 * 1000);
```

Sessions expire after thirty minutes without use. `sessionTimeout(0)` keeps
them until they're invalidated, but they never outlive the process. Schedulers
don't run while the process is suspended. Once it resumes, they'll run the
tasks that were due.

## Platform limitations

What a web view gives you differs per platform. The site runner accepts
everything that a request can have, but your code can only pass on what it
gets. Android's `WebViewClient.shouldInterceptRequest`, for instance, doesn't
provide the body of a `POST`, only has single-valued headers and can't
answer with a redirect, so forms are better sent with `GET` there, or through
a JavaScript bridge.

On iOS, a `WKURLSchemeHandler` does provide the body of a `POST`, but
`HTTPURLResponse` takes one value per header name, so several `Set-Cookie`
headers can't be passed on, and a `WKURLSchemeTask` can't answer with a
redirect either. For what a page loads, like files and `fetch` calls, your bridge
can follow the redirects itself, by handling the `Location` of the response as a
new `GET` request. The cookie jar keeps the cookies that such a response sets.

That doesn't work for a page itself, since the web view would keep showing it at
the address it requested, and its relative links would resolve against that
address. `WKWebView` also ignores another URL in the response. Instead, your
bridge can answer the redirect of a page with a status of `200` and a page that
moves on by itself:

```html
<!DOCTYPE html><script>location.replace("/the/location")</script>
```

The web view is then at the new address, without an extra entry in its history.
Make sure to encode the `Location` as a JavaScript string. On iOS, a request is
for a page when the `mainDocumentURL` of the request is its `url`.

---

*Next learn more about [Hierarchical Properties](Hierarchical-Properties)*
