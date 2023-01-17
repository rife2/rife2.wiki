When implementing RIFE2 elements with classes, you can use convenient class
field annotations to automate the request and response state interactions.

## Available field annotations

Field annotations mirror the programmatic state access of the [processing
Context](Elements), the following annotations are available:

```java
@ActiveSite                // sets active site
@Body                      // sets request body
@Cookie                    // sets value of cookie with field name
@Cookie("foo")             // sets value of cookie with provided name
@FileUpload                // sets uploaded file with field name
@FileUpload("foo")         // sets uploaded file with provided name
@Header                    // sets header with field name
@Header("foo")             // sets header with provided name
@Parameter                 // sets parameter with field name
@Parameter("foo")          // sets parameter with provided name
@ParametersBean            // sets parameters from the bean properties
@PathInfo                  // sets path info
@Property                  // sets hierarchical property with field name
@Property("foo")           // sets hierarchical property with provided name
@RequestAttribute          // sets request attribute with field name
@RequestAttribute("foo")   // sets request attribute with provided name
@SessionAttribute          // sets session attribute with field name
@SessionAttribute("foo")   // sets session attribute with provided name
```

For instance, let's adapt the `HelloWorld` element to automatically receive
the value of parameter `name`.

```java
public class HelloWorld implements Element {
    @Parameter String name = "Unknown";
    
    public void process(Context c) {
        c.print("Hello World, " + name);
    }
}
```

After starting the web application, visit the route:
[http://localhost:8080/hello](http://localhost:8080/hello).

The element's `name` field has the default value `"Unknown"`, so as you visit
the URL without query parameters, you'll see the output:

```
Hello World, Unknown
```

Now, pass in a value through a query parameter:
[http://localhost:8080/hello?Joe](http://localhost:8080/hello?Joe).

As expected, you'll see:

```
Hello World, Joe
```

Now, let's change how the route's [path info mapping](Path-Info-Mapping) so that
the parameter can come in through the URL.

```java
get("/hello", PathInfoHandling.MAP(m -> m.p("name")), HelloWorld.class);
```

When you visit the URL
[http://localhost:8080/hello/James](http://localhost:8080/hello/James), you'll
see:

```
Hello World, James
```

In case your class field name is different from the expected parameter name, you
can
use the `value` annotation parameter.

For instance:

```java
public class HelloWorld implements Element {
    @Parameter("name")
    String firstName = "Unknown";
    
    public void process(Context c) {
        c.print("Hello World, " + firstName);
    }
}
```

## Data in/out flow

By default, all field annotations are set up for state flowing into your element
from the request. Most of the annotations, except for `FileUpload` and
`PathInfo`, support a `flow` parameter that allows state to also flow out from
your element fields into the response, or to be bidirectional and flow both in
and out.

For example, you could add a `counter` cookie to the `HelloWorld` element class
that will increase every time the element is processed:

```java
public class HelloWorld implements Element {
    @Parameter
    String name = "Unknown";
    
    @Cookie(flow = FlowDirection.IN_OUT)
    int counter = 1;
    
    public void process(Context c) {
        c.print((counter++) + " : Hello World, " + name);
    }
}
```

Parameters can also have outwards flow annotations, these will be detected by
the `URLBuilder` in `c.urlFor(route)`, and your template `{{v route:/}}` tags.

RIFE2 will look at the element currently in your context when the URL is being
generated and the element targeted by your route. Any output parameters that
have corresponding input parameter names on the target, will be automatically
added to the generated URL with the value they currently hold.

RIFE2 is smart enough to figure out which input parameters are used by the path
info mapping of your target route, and which ones are used by the parameter
annotations, and will take those into account for the URLs that are built.

---

*Next learn more about [Site](Site)*