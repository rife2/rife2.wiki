RIFE2's elements are the main building blocks of your web application.

You can use them in three ways:

* Lambdas that are implemented together with the route definition
* Classes that are instantiated as the route is processed
* Suppliers that provide an element instance as the route is processed

## Element lambdas

Implementing elements with lambdas is very concise and keeps the logic
together with one particular route. This can be useful for quick prototyping
or for very short pieces of logic.

When using lambdas, a single element instance is used for all the requests of
a particular route. You might be tempted to replace the lambda with an
anonymous inner class, but be aware that any fields that are added to that
class will then be shared amongst all the requests.

```java
get("/hello", c -> {
    c.print("Hello World");
});
```

## Element classes

Implementing elements with classes allows them to be handled by different
routes, structures your application and offers convenience features like
class [field annotations](Field-Annotations).

Each request will receive a different instance of the class and class fields
will only be available to that request.

```java
get("/hello", HelloWorld.class);
```

```java
public class HelloWorld implements Element {
    public void process(Context c) {
        c.print("Hello World");
    }
}
```

## Element suppliers

Element suppliers allow full control over the construction of your elements.
They offer all the features of element classes, but also allow non-default
constructors to be used. This can for instance be useful for dependency
injection.

Like for element classes, each request will receive a different element
instance, which the `Supplier` creates. RIFE2 also calls the `Supplier` once
when the route is set up, to find out the class of the element, so you should
keep side effects out of the element constructor.

```java
get("/hello", () -> new HelloMessage("Hello World"));
```

```java
public class HelloMessage implements Element {
    final String message_;

    public HelloMessage(String message) {
        message_ = message;
    }

    public void process(Context c) {
        c.print(message_);
    }
}
```

## The processing context

Every time an HTTP request get handled by a route, RIFE2 creates a processing
`Context` that provides convenient access to both request and response features,
and also adds new features that makes implementing web application logic much
easier.

The javadoc of the `Context` class describes all its methods.

The list below summarizes some of the most frequently used ones:

```java
c.print(Object o);                         // print the string representation of an object
c.print(Template t);                       // print a RIFE2 template
c.template();                              // instantiate template for element name 
c.template(String name);                   // instantiate template with specified name
c.generateForm(Template t, Object b);      // generate a HTML form for a bean
c.generateEmptyForm(Template t, Class c);  // generate an empty HTML form for a bean
c.removeForm(Template t, Class klass);     // removes a generated HTML form
c.urlFor(Route route);                     // generate the URL for an existing route

c.defer();                                 // stop execution and defer to servlet container
c.redirect(Object url);                    // stop execution and redirect to URL 
c.redirect(Route route);                   // stop execution and redirect to route
c.redirectPermanent(Object url);           // stop execution and permanently redirect to URL (v1.11)
c.redirectPermanent(Route route);          // stop execution and permanently redirect to route (v1.11)
c.respond();                               // stop execution and send the HTTP response
c.next();                                  // stop execution and process the next element

c.pathInfo();                              // the request path info that was captured
c.method();                                // the request method as an enum
c.parameters();                            // the request parameters (query, form, path info)
c.parameter(String name);                  // the first value of a named request parameter
c.parameterValues(String name);            // the value array of a named request parameter
c.parameterLocalDate(String name);         // the value of a date field, null when it isn't a date (v1.11)
c.parameterLocalDateTime(String name);     // the value of a datetime-local field (v1.11)
c.parameterLocalTime(String name);         // the value of a time field (v1.11)
c.parametersBean(Class klass);             // new bean instance with properties filled from parameters
c.parametersBean(Object bean);             // existing bean with properties filled from parameters
c.parametersBean(Class klass,
                 String prefix,
                 String group);            // new bean instance with a validation group's properties filled (v1.10)
c.parametersBean(Object bean,
                 String prefix,
                 String group);            // existing bean with a validation group's properties filled (v1.10)
c.parametersBean(Object bean,
                 String prefix,
                 Collection properties);   // existing bean with only these properties filled (v1.10)
c.body();                                  // the request body as a string
c.contentType();                           // the request content type
c.locale();                                // the request Locale
c.files();                                 // the map of files that were uploaded
c.file(String name);                       // a named uploaded file
c.cookieNames();                           // a list of the names of the cookies in this request
c.cookieValues();                          // a map of the cookie values in this request by name
c.cookieValue(String name);                // the value of a named cookie in this request
c.attribute(String name);                  // a named request attribute
c.attributeNames();                        // a list of request attribute names
c.header(String name);                     // a named request header
c.headerNames();                           // a list of request header names
c.session();                               // the request's Session
c.pause();                                 // pauses execution with a continuation

c.setParameter(String name, Object value); // set parameter value for URL generation
c.setParametersBean(Object bean);          // set URL generation parameter values from bean properties
c.addCookie(CookieBuilder b);              // build and add a cookie to the response
c.removeCookie(String name);               // remove a cookie from the response
c.addHeader(String name, String value);    // add a string header to the response
c.addDateHeader(String name, long date);   // add a date header to the response
c.setStatus(int statusCode);               // set the response status
c.enableTextBuffer(boolean flag);          // the response text buffer on/off (default: on)
c.clearBuffer();                           // clear the response text buffer
c.flush();                                 // flush the response text buffer
c.setContentType(String type);             // set the response content type
c.setLocale(Locale locale);                // set the response Locale
c.outputStream();                          // get the response OutputStream
c.setContentLength(int length);            // set the response content length

c.request();                               // direct access to the Request methods
c.response();                              // direct access to the Response methods

// ... and much more ...
```

As of RIFE2 v1.11, a date or a time in a bean is also accepted in the formats
that a browser sends for `date`, `datetime-local` and `time` fields, like
`2026-12-24`. With a `format` constraint, a property only accepts that format.

The cookie methods read the cookies that the request brought. A cookie that
you add to the response goes to the client and only comes back with its next
request, so a later step of the same request doesn't see it. Keep a value that
the rest of the request needs in a request attribute.

## File uploads

`c.file(name)` gives you an `UploadedFile`, whose `getFile()` is a temporary file
on the server:

```java
post("/photo", c -> {
    if (c.isFileEmpty("photo")) {
        c.print("Choose a photo that's smaller than 2 MB.");
        return;
    }
    Files.copy(c.file("photo").getFile().toPath(), photos.resolve(newName()));
    c.print("Thanks!");
});
```

The temporary file is deleted when the request ends. Move or copy it when you
want to keep it, also when another thread or a later step of a
[continuation](Continuations) still needs it.

> **NOTE:** Before RIFE2 v1.11, uploaded files were only deleted when the JVM
> exited. That still happens to the files that are left at that time.

RIFE2 reads the form once it has found a route for the request, and
`RifeConfig.engine()` limits how much of it is accepted:

| Setting | Default | What happens beyond it |
|---|---|---|
| `setFileUploadSizeLimit` | 2 MiB for each file | the file is dropped and `wasSizeExceeded()` is `true`, or the answer is 413 with `setFileUploadSizeException(true)` |
| `setFileUploadTotalSizeLimit` | 10 times the limit of a file, for all the files together (v1.11) | 413 |
| `setMultipartPartLimit` | 1000 values and files (v1.11) | 400 |
| `setMultipartTextSizeLimit` | 2 MiB for everything outside the files (v1.11) | 400 |

`setFileUploadSizeCheck(false)` turns off the first two. A form that stops
before its end is answered with 400.

### Settings for a site or a group

`uploads` in the `setup()` method of a site or a group sets where its files are
stored and how large they can be:

```java
public class MySite extends Site {
    static final long MB = 1024 * 1024;

    public void setup() {
        uploads(u -> u.directory(Path.of("/var/lib/mysite/uploads")).sizeLimit(5 * MB));
        post("/avatar", Avatar.class);

        group("/videos", new Router() {
            public void setup() {
                uploads(u -> u.sizeLimit(500 * MB));
                post("/add", AddVideo.class);
            }
        });
    }
}
```

| Method | Setting of `RifeConfig.engine()` that it replaces |
|---|---|
| `directory` | `setFileUploadPath` |
| `sizeLimit` | `setFileUploadSizeLimit` |
| `totalSizeLimit` | `setFileUploadTotalSizeLimit` |
| `sizeCheck` | `setFileUploadSizeCheck` |
| `sizeException` | `setFileUploadSizeException` |
| `partLimit` | `setMultipartPartLimit` |
| `textSizeLimit` | `setMultipartTextSizeLimit` |

What a group doesn't set comes from the groups around it, then from the site,
and finally from `RifeConfig.engine()`. A `sizeLimit` without a
`totalSizeLimit` also sets the limit of all files together to ten times that
size. `c.router().uploadSettings().getSizeLimit()` gives you the limit of the
route that's handled, to tell a visitor about it.

RIFE2 reads the form before the elements that you add with `before()`. A visitor
who isn't logged in can therefore send files up to the limit of the group before
your site refuses them, so only raise it for the routes that need it.

> **NOTE:** `uploads` is available as of RIFE2 v1.11.

### The upload directory

RIFE2 creates the upload directory so that only the user that runs your
application can open it. A directory that exists already keeps its permissions.

Each process has its own directory inside it, with a file named `lock` that
stays locked while the process runs. The users that can read the upload
directory can read this one too, for instance to check the files for viruses. When a process is killed during a
request, its uploaded files stay behind. The next time that a site starts with
the same upload directory, RIFE2 removes them, but never the files of a process
that still runs. Give each computer its own upload directory when they share a
network drive, since not every network drive has locks that work between
computers.

> **NOTE:** the directory for each process and the removal of files that were
> left behind are available as of RIFE2 v1.11.

---

*Next learn more about [Field Annotations](Field-Annotations)*