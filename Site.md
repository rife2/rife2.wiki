Your RIFE2 `Site` implementation sets up all the routes that will be active in
your application.

`Site` extends `Router` and is intended to be the first, top-level router in
your application. You can group other `Router` implementations, but we'll get
into that later.

Let's take another look at the Hello World `Site` you created:

```java
public class AppSite extends Site {
    public void setup() {
        get("/hello", c -> c.print("Hello World"));
    }

    public static void main(String[] args) {
        new Server().start(new AppSite());
    }
}
```

The `setup()` method is called immediately after your site is being registered,
you can think of it as being equivalent to a constructor, with the advantage
that `setup()` can be implemented in an anonymous inner class when nesting
routers.  This means that you can create your routes in a constructor but also
as fields.

For instance:

```java
public class AppSite extends Site {
    Route hello = get("/hello", c -> c.print("Hello World"));
    // public static void main ...
}
```

## Type-safe links and URLs

Having a route available as a field, makes it possible to use it for URL
generation. For instance, let's add a new route that contains an HTML link
towards the previous `hello` route. In reality, we should be using templates
here, but for now let's just use string concatenation.

```java
public class AppSite extends Site {
    Route hello = get("/hello", c -> c.print("Hello World"));
    Route link = get("/link", c-> c.print("<a href='" + c.urlFor(hello) + "'>Hello</a>"));
    // public static void main ...
}
```

> **TIP** : You can find this [link example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloLink.java) in the RIFE2 GitHub repository.

The `c.urlFor(hello)` call takes the `hello` route field and generates an
absolute URL towards it, using the active context.

If you visit [http://localhost:8080/link](http://localhost:8080/link), you'll
notice that the link points to `http://localhost:8080/hello`.

Now, try to change the path section of the `hello` route, to `"/bonjour"`:
```java
public class AppSite extends Site {
    Route hello = get("/bonjour", c -> c.print("Hello World"));
    Route link = get("/link", c-> c.print("<a href='" + c.urlFor(hello) + "'>Hello</a>"));
    // public static void main ...
}
```

If you now visit [http://localhost:8080/link](http://localhost:8080/link),
you can see that the link has automatically been changed to
`http://localhost:8080/bonjour`.

One of the most brittle aspects of web application development is typing links
and URLs as text literals, without anything guaranteeing that they remain
correct when your routes change or when you deploy your application in different
web application contexts.

RIFE2's routing API allows all your application links to be generated correctly
without any effort on your behalf.

## Route groups

Routes can be grouped together to share an optional path prefix, and to also
have `before` and `after` elements apply to the processing of all the routes in
the group. This can be very useful to for instance implement features like
authentication or identification. Note that your main `Site` is also a `Router`,
so everything here applies there as well.

For instance, this site adds a group to the Hello World example:

```java
public class AppSite extends Site {
    Route hello = get("/hello", c -> c.print("Hello World"));
    Router group = group("/group", new Router() {
        public void setup() {
            before(c -> c.print("before "));
            get("/hello", c -> c.print("hello inside"));
            get("/bonjour", c -> c.print("bonjour inside"));
            after(c -> c.print(" after"));
        }
    });
    // public static void main ...
}
```

> **TIP** : You can find this [route group example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloGroup.java) in the RIFE2 GitHub repository.

When you visit [http://localhost:8080/group/hello](http://localhost:8080/group/hello),
in your browser you'll see:

```
before hello inside after
```

When you visit [http://localhost:8080/group/bonjour](http://localhost:8080/group/bonjour),
in your browser you'll see this instead:

```
before bonjour inside after
```

The `Router` you pass into a group can be implemented as a dedicated class,
allowing you to reuse sections of your web application or to share it across
different applications.

## Element chains

Using `before` and `after` alongside routes in your router setup, creates chains
of element execution flow:
```
before -> before -> route -> after -> after
```

By default, all the elements in this chain will be processed one after the
other. There are however situations where you want to have more control over
how this element chain is being processed.

This is possible through the following `Context` methods:

```java
c.defer();   // stop processing current chain and defer to servlet container
c.respond(); // stop processing current chain and send the HTTP response
c.next();    // stop processing current element and process next in the chain
```

## Error handling

Similarly to `before` and `after` applying to all the routes in a `Router`,
you can use `fallback` and `exception` to register elements that should apply
when paths can't be mapped to a router or when an exception occurs during
element execution. These elements answer with status 200 unless they set
another one themselves, for instance with `c.setStatus(404)` in a fallback and
`c.setStatus(500)` in an exception element.

Let's see what this could look like:

```java
public class AppSite extends Site {
    public void setup() {
        get("/error", c -> {
            throw new Exception("the error");
        });
        exception(c -> c.print("Oh no: " + c.engineException().getCause().getMessage()));
        fallback(c -> c.print("It's not here!"));
    }
    // public static void main ...
}
```

> **TIP** : You can find this [error handling example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloErrors.java) in the RIFE2 GitHub repository.

Try to visit [http://localhost:8080/treasure](http://localhost:8080/treasure),
and you'll see:

```
It's not here!
```

Visiting [http://localhost:8080/error](http://localhost:8080/error) will display:

```
Oh no: the error
```

Using custom elements for error handling, allows you to display intentional
messaging and layouts or to add detailed logging and tracking for your
application.

RIFE2 still logs the exceptions that reach the `exception` element, since it
can't tell an expected failure from a bug. Catch expected failures in the
element that causes them, or turn the logging off with
`RifeConfig.engine().setLogEngineExceptions(false)` and log what you need in
the `exception` element.

## Pretty error pages

When an exception isn't handled by an `exception` element, RIFE2 displays
a pretty error page with the full stack trace, and responds with HTTP
status 500. This also happens when the site fails to set itself up, for
every request until the application is restarted. These error pages are
very convenient during development, but they're turned on by default and
reveal the internals of your application to anyone visiting it.

For a production deployment, either register an `exception` element, or
turn the pretty error pages off:

```java
import rife.config.RifeConfig;

public class AppSite extends Site {
    public void setup() {
        RifeConfig.engine().setPrettyEngineExceptions(false);
        // ...
    }
    // public static void main ...
}
```

Exceptions that happen while handling a request are then passed on to the
servlet container, which responds with its own error page. Exceptions while
setting up the site are thrown right away, so the application fails to
start instead of serving error pages. RIFE2 still logs the exceptions of
requests, unless you turn that off with
`RifeConfig.engine().setLogEngineExceptions(false)`.

> **NOTE:** The HTTP status 500 of the pretty error pages is set as of RIFE2
> v1.11, before that they responded with status 200.

> **NOTE:** You can look into using [Hierarchical Properties](Hierarchical-Properties)
> in order to only turn the pretty error pages off when running in production.

---

*Next learn more about [Path Info Mapping](Path-Info-Mapping)*