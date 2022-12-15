RIFE2 treats HTTP GET, POST and multipart request parameters as one set of
parameters that are available through the [element](Elements) processing
`Context` methods and element class field [annotations](Field-Annotations).

It's also common in web applications to use portions of the URL to provide
parameter values to act upon. RIFE2 makes this easy by providing a path info
mapping API.

For example, we can change the Hello World example to take the user's first and
last name as parameters in the URL.

```java
public class App extends Site {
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
m.p(String name)                // expect a named parameter matching the \w+ regexp
m.p(String name, String regexp) // expect a named parameter matching a regexp
```

As you can see in the example above, each of these methods return the `m`
instance, allowing you to chain them together to conveniently express the
structure of the path info you're mapping.

---

*Next learn more about [Bidirectional Templates](Bidirectional-Templates)*