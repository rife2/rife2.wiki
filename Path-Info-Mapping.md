RIFE2 treats HTTP GET, POST and multipart request parameters as one set of
parameters that are available through the [element](Elements) processing
`Context` methods and element class field [annotations](Field-Annotations).

It's also common in web applications to use portions of the URL to provide
parameter values to act upon. RIFE2 makes this easy by providing a path info
mapping API.

For example, we can change the Hello World example to take the user's first and
last name as parameters in the URL.

```java
public class AppSite extends Site {
    public void setup() {
        get("/hello",
            PathInfoHandling.MAP(m -> m.p("first").s().p("last")),
            c -> c.print(c.parameter("first") + " " + c.parameter("last")));
    }
    // public static void main ...
}
```

If you for instance visit [http://localhost:8080/hello/Jimmy/John](http://localhost:8080/hello/Jimmy/John), 
you'll see the web page display:

```
Jimmy John
```

When the route is registered, the `PathInfoHandling.MAP()` method takes a lambda
that opens access to a concise DSL to express the path info mapping structure.

These are some of the DSL methods:

```java
m.s()                           // expect a path separator '/'
m.t(String literal)             // expect a string literal
m.p(String name)                // expect a named parameter matching the [\w-._~]+ regexp
m.p(String name, String regexp) // expect a named parameter matching a regexp
```

As you can see in the example above, each of these methods return the `m`
instance, allowing you to chain them together to conveniently express the
structure of the path info you're mapping.

## Multiple mapping patterns

Sometimes, the same logic can be served by multiple path info mapping patterns.
This can be achieved in RIFE2 by simply listing multiple mapping definitions
one after the other, they will be considered in the order they've been defined
in until one of them matches.

For instance, your element might want to handle either the person's first name
or their full name:

```java
public class HelloPerson implements Element {
    @Parameter String first;
    @Parameter String last;
    public void process(Context c) {
        c.print(first);
        if (last != null) {
            c.print(" " + last);
        }
    }
}
```

It can then be mapped in the following way:

```java
public class AppSite extends Site {
    public void setup() {
        get("/hello", PathInfoHandling.MAP(
            m -> m.p("first"),
            m -> m.p("first").s().p("last")), HelloPerson.class);
    }
    // public static void main ...
}
```

> **TIP** : You can find this [path info example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloPathInfoMapping.java) in the RIFE2 GitHub repository.

Both the URLs [http://localhost:8080/hello/Jimmy](http://localhost:8080/hello/Jimmy)
and [http://localhost:8080/hello/Jimmy/John](http://localhost:8080/hello/Jimmy/John)
will now work.

When `c.urlFor` or a `route:` tag builds a URL for this route, it uses the
first mapping whose parameters are all given and adds the other parameters to
the query string. Here, a URL with both names becomes `/hello/Jimmy?last=John`,
so put the mapping with the most parameters first when you want all of them in
the path.

---

*Next learn more about [Continuations](Continuations)*