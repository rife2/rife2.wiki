When implementing RIFE2 elements with classes, you can use convenient class
field annotations to automate the request and response state interactions.

## Available field annotations

Field annotations mirror the programmatic state access of the [processing
Context](Elements), the following annotations are available:

```java
@ActiveSite                // sets active site
@Body                      // sets request body
@Config                    // sets a config parameter or list with field name
@Config("foo")             // sets a config parameter or list with provided name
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
[http://localhost:8080/hello?name=Joe](http://localhost:8080/hello?name=Joe).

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
from the request. Some of the annotations support a `flow` parameter that allows
state to also flow out from your element fields into the response, or to be
bidirectional and flow both in and out.

> **NOTE** : the RIFE2 element data flow is described from the perspective of the
> web application running on the server, not from the perspective of the web browser
> or the visitor.

### Cookie data flow

For example, you could add a `counter` cookie to the `HelloWorld` element class
that will increase every time the element is processed:

```java
public class HelloWorld implements Element {
    @Cookie(flow = FlowDirection.IN_OUT)
    int counter = 1;

    public void process(Context c) {
        c.print("counter " + (counter++));
    }
}
```

> **TIP** : You can find this [cookie flow example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloCookieFlow.java) in the RIFE2 GitHub repository.

In the example above, the `counter` cookie field will be filled in when a
cookie of that name was sent with the request.

> **NOTE** : If you're following along with the example code, make sure to
> remove the path info mapping from the route and restore it to a regular
> get request: `get("/hello", HelloWorld.class);`

Let's step through what happens in the example above when you visit the
element:

* the first request will not have a cookie of name `counter`, so the field
  will have the default value of `1`
* the `counter` value `1` is printed to the output and then the counter
  is incremented
* the element processing finishes, RIFE2 detects that `counter` is a `Cookie`
  with an `OUT` flow, making it automatically add a cookie with the name
  `counter` and setting it to the value `2` (the incremented value)
* the browser renders the page and receives the cookie `counter` with value `2`
* when this route is accessed again, the `counter` cookie will be present,
  RIFE2 will fetch its value and inject it into the `counter` field with the
  value `2`
* the `counter` value `2` is printed to the output and the value is incremented
* RIFE2 detects that it's an `OUT` flow `cookie` again, updating the cookie to
  `3` now
* ... and so on

### Parameter data flow

Let's take a look at how an outward flow can be used for parameter annotations.

Parameters can also have outwards flow annotations, these will be detected by
the `URLBuilder` in `c.urlFor(route)`, and your template `{{v route:/}}` tags.

RIFE2 will look at the element currently in your context when the URL is being
generated and the element targeted by your route. Any output parameters that
have corresponding input parameter names on the target, will be automatically
added to the generated URL with the value they currently hold.

RIFE2 is smart enough to figure out which input parameters are used by the path
info mapping of your target route, and which ones are used by the parameter
annotations, and will take those into account for the URLs that are built.

Let's take a look at an example with two elements that provide counter logic
by linking towards each-other and themselves:

```java
public class HelloParameterFlow extends Site {
    public static class StartCounter implements Element {
        @ActiveSite HelloParameterFlow site;
        
        @Parameter(flow = FlowDirection.OUT)
        int counter;

        public StartCounter(int counter) { this.counter = counter; }

        public void process(Context c) {
            c.print("<a href='" + c.urlFor(site.count) + "'>start " + counter + "</a>");
        }
    }

    public static class Counter implements Element {
        @ActiveSite HelloParameterFlow site;
        
        @Parameter(flow = FlowDirection.IN_OUT)
        int counter;

        public void process(Context c) {
            c.print("counter " + (counter++) + "<br>");
            c.print("<a href='" + c.urlFor(site.count) + "'>add</a><br>");
            c.print("<a href='" + c.urlFor(site.start) + "'>restart 1</a><br>");
            c.print("<a href='" + c.urlFor(site.start10) + "'>restart 10</a>");
        }
    }

    Route start = get("/start", () -> new StartCounter(1));
    Route start10 = get("/start10", () -> new StartCounter(10));
    Route count = get("/count", Counter.class);
    
    // public static void main ...
}
```

> **TIP** : You can find this [parameter flow example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloParameterFlow.java) in the RIFE2 GitHub repository.

Let's step through what happens in the example above:

* the `/start` route is set up to with an `Element` supplier that initializes
  the counter field to `1` in the constructor
* when that `/start` route is visited, it generates a URL towards the `count`
  route of the site
* since the `counter` field is annotated with the `OUT` flow direction, RIFE2
  looks at the `count` route's element `Counter` and detects that it also
  has a `counter` parameter and that it's annotated with an `IN` flow
* since the parameter names match and `OUT` connects to `IN`, RIFE2 will
  automatically include the value of the `counter` field as a query parameter
  when it generates the URL with `c.urlFor(site.count)`, if you look at the
  actual URL, it will be `http://localhost:8080/count?counter=1`
* when that link is followed, the `Counter` element's `counter` field that's
  annotated as a parameter with an `IN` flow (`IN_OUT` includes `IN`), will
  be automatically populated with the value of the parameter, which is `1` in
  this case
* now `Counter` prints the current counter and increments its value afterward,
  becoming `2`
* then it generates three links:
  * `site.count` which links to itself:  
    RIFE2 again detects that `counter` has an `OUT` flow that it can connect to
    the same parameter in the destination route having an `IN` flow (which is
    `IN_OUT` on the same field in this case), the query parameter with value
    `2` will be added (`http://localhost:8080/count?counter=2`)
  * `site.start` which starts the count over from `1`:  
    RIFE2 sees there's a `counter` parameter field with an `OUT` flow, but the
    destination route has no `IN` flow on that parameter, so the URL is
    generated without the query parameter (`http://localhost:8080/start`)
  * `site.start10` which starts the count over from `10`:  
    the same rules apply as for the previous link, but the `start10` route
    instead uses an element supplier that initializes the `counter` field
    to the value `10`, the start link that's generated will now include
    a query parameter with value `10` (`http://localhost:8080/count?counter=10`)
* when you continue clicking the `add` link in the `Counter` element, the
  `counter` parameter keeps getting incremented and automatically added as
  a query parameter to the query string

Using field annotations dataflow makes passing state between the elements of
your site very intuitive.

---

*Next learn more about [Site](Site)*