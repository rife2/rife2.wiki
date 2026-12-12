When an HTTP request is handled by a RIFE2 web application, your `Site`
implementation will be used to determine where the request will be routed to.

You can specify how this happens by creating a set of routes.

A route contains the following parts:

* HTTP method
* Route path
* Path info handling (optional)
* Java execution element

Routes are evaluated in the order they are defined.

Let's take a look at what the anatomy of the [Hello World](Getting-Started)
route looks like by adding the optional path info handling.

```java
// HTTP method   Route path  Path info handling       Java execution element
get(             "/hello",   PathInfoHandling.NONE,   c -> c.print("Hello World"));
```

An exact match of an HTTP `get` request with the `/hello` URL will execute this
route. The `Element` implementation is a lambda that receives the `c` argument
of the `Context` type, and that is then used to print out the text
`"Hello World"`. 

## HTTP method

The following HTTP methods are supported.

```java
get("/g",     c -> { /* retrieve data        */ });
post("/p",    c -> { /* create data          */ });
getPost("/f", c -> { /* retrieve/create data */ });
put("/u",     c -> { /* update data          */ });
delete("/d",  c -> { /* delete data          */ });
patch("/a",   c -> { /* partial update       */ });
route("/r",   c -> { /* do anything          */ });
```

When `get`, `post`, `getPost`, `put`, `delete` or `patch` are used, only those HTTP
methods will be considered for the route. Using `route`, doesn't filter on the
HTTP method and only `path` and `path info handling` will be evaluated for
routing.

Note that when creating a public facing HTML website, `get` and `post`
are the common HTTP methods, the other methods are more applicable to REST
web services.

### HEAD requests

A route that handles `GET` also answers `HEAD` requests for the same path.
The element runs as it would for `GET` and the response keeps its status and
headers, but the servlet container doesn't send its content. Link checkers,
uptime monitors and crawlers commonly use `HEAD` to check that a page exists.

The element can tell the two apart through `c.method()`, for instance to skip
expensive work that only produces content. To respond differently to `HEAD`,
you can register a route for it explicitly. It will take precedence over the
`GET` route, whichever is registered first:

```java
get("/report",  c -> { /* render the report    */ });
head("/report", c -> { /* only set the headers */ });
```

A route that's registered with `route` without any methods handles them all,
but it isn't an explicit `HEAD` route. Between such a route and a `GET` route
for the same path, the one that was registered first answers `HEAD`, like it
does for `GET`.

> **NOTE:** As of RIFE2 v1.11, `GET` routes answer `HEAD` requests. Before
> that, they responded with status 404 unless `head`, `headGet`, `headPost` or `headGetPost`
> registered a route for `HEAD`.

## Route path

The `route path` is a string literal that needs to match the path section of the
URL that follows the web application context. When running RIFE2 with the
embedded server, the web application context is empty, however when deploying
a `war` archive, this can be different. RIFE2 will automatically compensate for
changing web application contexts by only considering the URL section that
follows the web application context for routing.

How the route path is matched, is determined by the path info handling.

Requests whose path ends in one of the
[pass-through suffixes](Static-Resources-Bld#configure-the-pass-through-types),
like `/robots.txt` or `/app.js`, are handed to the static files and never reach
a route. The paths under `/__rife__/` are reserved for RIFE2 itself, like the
stream of the [reload script](Hot-Reload#the-reload-script). As of RIFE2 v1.11, registering
a route with a path like that logs a warning.

## Path info handling

Once a request matches the `HTTP method` and the `route path`, three options
are available for evaluating the remainder of the URL, called the path info.

* `PathInfoHandling.NONE`  
   Default behavior, the route path has to be an exact match and no path info
   is used.  
* `PathInfoHandling.CAPTURE`  
   The route path matches the beginning of the URL path and the remainder is
   captured as the path info.
* `PathInfoHandling.MAP()`  
   The route path matches the beginning of the URL path and the path info
   has to match the [mapping structure](Path-Info-Mapping).

## Java execution element

The `Element` implementations are where the logic of your application lives.

In all the examples so far, elements have been lambdas that are very concise
and convenient for short pieces of code.

Once your logic becomes more involved, RIFE2 expects you to create separate
element classes and to pass these into the route definition. 

For example, let's change the [Hello World](Getting-Started) example to use
a `HelloWorld` element class.

Create an `elements` package for organization:

```console
mkdir src/main/java/hello/elements
```

Then create the `src/main/java/hello/elements/HelloWorld.java` class:

```java
package hello.elements;

import rife.engine.*;

public class HelloWorld implements Element {
    public void process(Context c) {
        c.print("Hello World");
    }
}
```

Finally, adapt the `Site`'s route to use the `Element` class instead:

```java
package hello;

import rife.engine.*;
import hello.elements.*;

public class AppSite extends Site {
    public void setup() {
        get("/hello", HelloWorld.class);
    }
   // public static void main ...
}
```
---

*Next learn more about [Elements](Elements)*