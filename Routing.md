When an HTTP request is handled by a RIFE2 web application, your `Site`
implementation will be used to determine where the request will be routed to.

You can specify how this happens by creating a set of routes.

A route contains the following parts:

* HTTP method
* Route path
* Path info handling (optional)
* Java execution element

Routes are evaluated in the order they are defined.

Let's take a look at what the anatomy of the [Hello World](Getting-Started) route
looks like by adding the optional path info handling.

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
get("/g",    c -> { /* retrieve data  */ });
post("/p",   c -> { /* create data    */ });
put("/u",    c -> { /* update data    */ });
delete("/d", c -> { /* delete data    */ });
patch("/a",  c -> { /* partial update */ });
route("/r",  c -> { /* do anything    */ });
```

When `get`, `post`, `put`, `delete` or `patch` are used, only those HTTP
methods will be considered for the route. Using `route`, doesn't filter on the
HTTP method and only `path` and `path info handling` will be evaluated for
routing.

Note that when creating a public facing HTML website, `get` and `post`
are the common HTTP methods, the other methods are more applicable to REST
web services.

## Route path

The `route path` is a string literal that needs to match the path section of the
URL that follows the web application context. When running RIFE2 with the
embedded server, the web application context is empty, however when deploying
a `war` archive, this can be different. RIFE2 will automatically compensate for
changing web application contexts by only considering the URL section that
follows the web application context for routing.

How the route path is matched, is determined by the path info handling.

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
   has to match the mapping structure.

## Java execution element

The `Element` implementations are where the logic of your application lives.

In all the examples so far, elements have been lambdas that are very concise
and convenient for short pieces of code. When using lambdas, a single element
instance is used for all the requests of a particular route. You might be 
tempted to replace the lambda with an anonymous inner class, but be aware
that any fields that are added to that class will then be shared amongst all
the requests.

Once your logic becomes more involved, RIFE2 expects you to create separate
element classes and to pass these into the route definition. Each request
will then receive a different instance of the class and fields will only be
available to that request.

For example, let's change the [Hello World](Getting-Started) example to use
a `HelloWorld` element class.

Create an `elements` package for organization:

```shell
mkdir app/src/main/java/hello/elements
```

Then create the `app/src/main/java/hello/elements/HelloWorld.java` class:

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

public class App extends Site {
    public void setup() {
        get("/hello", HelloWorld.class);
    }

    public static void main(String[] args) {
        new Server().start(new App());
    }
}
```
---

### Next learn more about [Elements](Elements)