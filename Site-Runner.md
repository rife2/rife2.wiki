A RIFE2 site can also run inside your own application, in the same process,
without a servlet container and without a socket. Your application passes the
requests it receives to the site, from its own web view for instance, and gets
the responses back. An app with a web view on a phone or a desktop needs this,
and it's also useful for a command line tool that renders pages, a serverless
function, or a test that goes through the real request handling.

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

The URLs that your site builds use that origin. You can also set
`serverPort(int)` and `contextPath(String)` when you need them, and
`properties()` gives you the [hierarchical properties](Hierarchical-Properties)
that the site is set up with. When you already have your own properties, pass
them to `new SiteRunner(properties)`.

Several site runners can run side by side, but the `RifeConfig` engine settings
are shared by all the sites of a process. The proxy root URL doesn't apply to a
site runner, since you set its scheme and server name directly.

`stop()` shuts the site down, closes the detached event streams that are still
open and forgets the sessions. Schedulers and datasources belong to the whole
process, so when your application ends, call
`Scheduler.stopAllActiveSchedulers()` and `Datasource.closeAllActiveDatasources()`
yourself.

## Handling requests

A simple `GET` only needs the path and its raw query string. For anything else,
describe the request with `SiteRequest`:

```java
var response = runner.handle("/greet?lang=fr");
response.getStatus();  // 200
response.getText();    // the page

response = runner.handle("/login", new SiteRequest(RequestMethod.POST)
    .header("Content-Type", "application/x-www-form-urlencoded")
    .bodyAsBytes(body));
```

Every request method is supported. A header can have several values and its
name isn't case-sensitive, and the body can be text, bytes or a stream.

RIFE2 parses the parameters itself, the same way as for a deployed site: from
the query string, from the urlencoded bodies of `POST`, `PUT` and `PATCH`
requests, and from multipart bodies with the usual
[upload limits](Elements#file-uploads). Like with
Jetty, a request is answered with 400 when it has a malformed escape like
`%zz`, or a urlencoded body that's larger than 200000 bytes or has more than
1000 parameter names. `maxFormContentSize(int)` and `maxFormParameters(int)`
change those limits.

The cookies come from the `Cookie` header and the locales from
`Accept-Language`. A request can only be handled once.

There's no servlet request or response behind a site that runs like this, so
`getHttpServletRequest()` and `getHttpServletResponse()` return `null`, like
they do during [out-of-container testing](Out-of-container-Testing).

`getHttpHeaders()` of `SiteResponse` gives the headers as they would go over HTTP, with a
`Set-Cookie` header for each cookie, attributes included. Redirects, `HEAD`
requests, the exception route, the error page and gzip compression all behave
like in a deployed site. Without a listener, the response also has a
`Content-Length`, for `HEAD` requests too. With a listener, only the static
files and the elements that set one themselves have it, since the headers are
given before the content is known.

### Requests that the site doesn't handle

When no route handles a request and no static file is served for it, the
response has the status 404 and `isHandled()` returns `false`, so that your
application can still answer the request itself. When an element sends a 404,
`isHandled()` stays `true`.

## Streaming responses

A response is kept in memory by default. For large downloads and event streams,
you can receive it while it's being written, with a `SiteResponseListener`:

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

The content is collected until the site flushes it or until there's 32 KB of
it, so a page arrives in a few calls instead of one for each part of its
template. An event stream is flushed after each event, so every event reaches
your listener right away. The response is committed as soon as content is
written to its output stream though, so set the status and the headers before
you write to `c.outputStream()` yourself.

A response always ends with exactly one call to `completed`, `failed` or
`cancelled`, and no other call comes after it. That's where you let go of what
you set up for the response, a native context for instance.

With a listener, the failures of the site go to `failed`, and so do the requests
that still arrive after the runner was stopped. `handle` then only throws for a
mistake in how it's called, like a request that was already handled or a runner
that wasn't started, and in that case your listener isn't called at all. Like with a
servlet container, a session can't be started anymore once the headers have
reached your listener, since its cookie can't be sent then.

A [detached event stream](Server-Sent-Events#broadcasting-to-many-clients)
stays open after `handle` has returned. Its events reach the listener from the
threads that send them, and `completed` is called when the connection is closed.
When you don't need it anymore, because the web view stopped loading for
instance, call `request.cancel()` from any thread. This closes the event stream,
makes what the element still writes fail like on a closed connection, and makes
sure that no new listener call starts. A call that is already under way on
another thread still finishes, and `cancelled` is called once it has.

Without a listener, a detached event stream is closed as soon as its element
returns, and the response holds the events that were sent until then.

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
[pass-through suffix](Static-Resources-Bld).

* The content type comes from the extension.
* A conditional request gets `304 Not Modified` when the file hasn't changed.
* Byte ranges are supported, which web views use for media.
* Paths can't leave the static base, not even through symbolic links, and
  `WEB-INF` and `META-INF` stay private like with a servlet container.
* The `META-INF/resources` directory of web jars is always searched too, even
  without a static base.

## Sessions and cookies

Sessions are kept in memory and identified with a session cookie, like with a
servlet container. `sessionTimeout(int)` sets after how many seconds an unused
session expires. Unlike with a servlet container, a `;jsessionid=` path
parameter doesn't identify a session unless you turn it on with
`sessionUrlParameters(true)`, since such a link can put someone in another
person's session.

A custom scheme isn't `https`, so its requests aren't secure, and a cookie jar
or a web view drops the cookies that are marked as secure. When your scheme can
only be reached from within your application, `secure(true)` makes its requests
secure.

A web view app needs a cookie jar. `WKWebView` on iOS doesn't keep any cookies
for a custom scheme, so without a jar, every request would start a new session.
Whether other web views keep them depends on the platform, so check that for
yours. You also need a jar when your application talks to the site without a
web view.

A `SiteCookieJar` does what a browser does with cookies: it keeps the cookies
that the responses set, and adds them to the requests they apply to, by host,
domain, path, expiry and secure flag. The cookies never reach the web view, so
scripts don't see them. `document.cookie` stays empty, and a cookie that a
script sets never reaches the site, since the jar replaces the `Cookie` header
of the request.

Like a browser, the jar leaves cookies out of a request that another site makes,
like a frame of another site inside a page:

* A `SameSite=Strict` cookie is left out.
* A `Lax` cookie, or one without `SameSite`, is only sent with a request that
  opens a page without changing anything.

So a `POST`, or a request that a script or a frame of the other site makes,
gets none of these cookies. The jar knows that another site made the request through the `Sec-Fetch-Site`
header, or otherwise through `Origin`. A web view inside an app usually only sends
`Origin`, and only with a `POST`, so a `GET` of an image or a script by another
site's frame still gets the cookies, and the CSRF tokens of your site protect
it. An `Origin` of `null` counts as another site. A sandboxed frame
sends it, but so does a page on its own posts when its referrer policy is
`no-referrer`, so inside an app, use `same-origin` or `strict-origin` to keep
those cookies.

With a `SiteCookieStore`, the cookies that have an expiry survive a restart of
your application, which a remembered login needs for instance.
`SiteCookieFileStore` keeps them in a file, which it replaces as a whole so that
it's never left half written. These cookies can be credentials, so put the file
in storage that your application protects:

```java
var store = new SiteCookieFileStore(new File(dataDirectory, "cookies"));
var jar = new SiteCookieJar(store);

var runner = new SiteRunner()
    .cookieJar(jar)
    .start(new MySite());
```

You can also implement `SiteCookieStore` yourself, to keep the cookies in the
keychain of your platform for instance. `SiteCookieFileStore` only uses
`java.io`, since parts of `java.nio.file` make Apple ask for a reason in the
privacy manifest of an iOS app.

## Threads

Requests can be handled from any number of threads at the same time. A request
runs on the thread that calls `handle`, which works well with native libraries
that are called from threads that your application attaches, and with virtual
threads. A request starts no threads, apart from a short one that now and then
purges the [continuations](Continuations) that expired, and once it has been
handled, its thread doesn't keep a continuation active anymore.

## Native image

A site that runs like this can be compiled into a native library or executable
with [GraalVM Native Image](GraalVM-Native-Image). Its classpath needs the RIFE2
jar and `jakarta.servlet-api`, but neither Jetty nor Tomcat. Templates have to
be precompiled and continuations instrumented ahead of time, as that page
describes.

The site runner API is plain Java. To call it from a web view, an app needs C
functions that wrap `handle`, with callbacks for the listener, and code on the
side of the web view that calls them. RIFE2 has the C functions in
`rife.nativeapp`, which native-image only exports when it builds a shared
library.

`NativeApp` starts the site that `META-INF/services/rife.engine.Site` names, or
that a `rife.nativeapp.SiteProvider` named the same way creates. It gives the
site the platform, the directories and the address that the app has for it as
`rife.nativeapp.*` properties, which
[rife2-native-app](https://github.com/rife2/rife2-native-app#the-site) lists. A
template includes `<!--v context:nativeAppScript/-->` in its `<head>` for the
script that the pages need inside an app.

The side of the web view is in
[rife2-native-app](https://github.com/rife2/rife2-native-app): a Swift package
for iOS, macOS and visionOS apps, the classes for Android apps, the program for
Linux apps, and a bld extension that builds the native library and checks that
it answers like the JVM does.

### Bridging a web view yourself

Your own bridge is a few hundred lines for both sides, but a few things are
easy to get wrong:

* Give each request an id and keep the `SiteRequest` in a map, so that the web
  view can cancel it. Remove it when the listener gets its final call, or right
  after `handle` returns when `isDetached()` of the response is `false`.
* Let go of the context that your callbacks use only in `completed`, `failed`
  or `cancelled`.
* Catch what `handle` throws. An exception that leaves a C entry point ends
  your app, even when it's only a mistake in how `handle` was called.
* The bytes of `content` are only valid during the call, so pin or copy them
  before they go into native code.
* Attach each thread that calls into the native library to its isolate.
* Never call back into a task that the web view has stopped. On iOS, WebKit
  raises an exception for that, which ends your app.
* Read the body of a request from wherever your platform puts it. On iOS,
  that's `httpBody` or `httpBodyStream`.
* Use `getSingleValueHttpHeaders()` for the response headers, since iOS and
  Android both take one value per name.

Nothing in the site runner depends on a home or working directory. Uploaded
files are written to the file upload path of the engine configuration, which is
inside the temporary directory by default. Set it to a directory that your
application owns:

```java
public void setup() {
    uploads(u -> u.directory(dataDirectory.resolve("uploads")));
    // ...
}
```

An uploaded file is deleted when its request ends. When the system kills your
application during a request, the file stays until the next time that the site
starts, see [the upload directory](Elements#the-upload-directory). RIFE2 keeps a
file in that directory locked while your application runs. On iOS, use a
directory in the container of the application itself and not one that it shares
with its extensions, since the system can end an application that keeps a file
in a shared container locked while it's suspended.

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
don't run while the process is suspended, and run the tasks that were due once
it resumes.

## Platform limitations

The site runner accepts everything that a request can have, but your code can
only pass on what the web view of each platform gives it. Android's `WebViewClient.shouldInterceptRequest`, for instance, doesn't
give the body of a `POST`, only has single-valued headers, and can't answer with
a redirect, so send forms with `GET` there, or through a JavaScript bridge.

On iOS, a `WKURLSchemeHandler` does give the body of a `POST`, but
`HTTPURLResponse` takes one value per header name, so several `Set-Cookie`
headers can't be passed on, and a `WKURLSchemeTask` can't answer with a redirect
either. For what a page loads, like files and `fetch` calls, your bridge can
follow a redirect itself, by handling the `Location` of the response as a new
`GET` request.

That doesn't work for a page itself, since the web view would keep showing it at
the address it requested, and its relative links would be relative to that address.
`WKWebView` also ignores another URL in the response. Instead, your bridge can
answer the redirect of a page with the status `200` and a page that moves on by
itself:

```html
<!DOCTYPE html><script>location.replace("/the/location")</script>
```

The web view is then at the new address, without an extra entry in its history.
Encode the `Location` as a JavaScript string. On iOS, a request is for a page
when the `mainDocumentURL` of the request is its `url`.

---

*Next learn more about [Hierarchical Properties](Hierarchical-Properties)*
