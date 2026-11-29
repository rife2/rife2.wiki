Dependency Injection (DI) allows you to decouple your elements from any concrete
dependencies. Instead of looking dependencies up, you pass them in so that you
can freely switch them out when necessary.

This can be very useful during testing, where you can for instance provide mock
versions of your dependencies. Another benefit is that you can provide
interfaces for your dependencies, only coupling your elements to APIs and not
to concrete implementations.

RIFE2 provides three techniques to achieve this:

* [Hierarchical Properties](Hierarchical-Properties) and the `@Property`
  [field annotation](Field-Annotations)
* Your main [site](Site) and the `@ActiveSite`
  [field annotation](Field-Annotations)
* [Element suppliers](Elements) instead of Element lambdas, or Element classes

Let's take a look at each of these: 

## DI with hierarchical properties

When you use element classes or element suppliers for your route definition,
RIFE2 supports field annotations that will inject various types of data into
your element instances before they are processed.

One such field annotation is `@Property`.

For instance, let's inject the datasource that should be used for database
operations into an element:

```java
public class HelloDependencyInjection extends Site {
    public static class ServiceUser implements Element {
        @Property Datasource datasource;

        public void process(Context c) {
            // use the datasource
        }
    }

    public void setup() {
        get("/service", ServiceUser.class);
    }
}
```

Now, anywhere in the property hierarchy, you can set a `datasource` property
that will be injected into the `ServiceUser` element.

For instance in a test:

```java
var m = new MockConversation(new HelloDependencyInjection());
m.properties().put("datasource",
    new Datasource("org.h2.Driver",
        "jdbc:h2:./embedded_dbs/h2/hello", "sa", "", 5));

m.doRequest("/service");
```

or in your `main` method:

```java
public class HelloDependencyInjection extends Site {
    // ...
    public static void main(String[] args) {
        new Server()
            .start(new HelloDependencyInjection())
            .properties().put("datasource",
                new Datasource("org.hsqldb.jdbcDriver", 
                    "jdbc:hsqldb:.", "sa", "", 5));
    }
}
```

`ServiceUser` now gets different datasources injected depending on the
situation.

> **TIP:** when your application is deployed as a war archive, the servlet
> container only supports strings for the init parameters in `web.xml`. These
> are what typically would populate the hierarchical properties of that layer.
> However, RIFE2 allows you to extend the `RifeFilter` class that is used the
> `web.xml` and create your own version. This allows you to implement
> `setupProperties()`, which makes it possible to put any type of object in
> the hierarchical properties.

## DI with `@ActivateSite`

Your `Site` implementation is the starting point of your RIFE2 application, it's
the root of the hierarchy of elements, routers, ... That usually makes the
`Site` a perfect candidate to contain application-wide services.

Elements can use the `@ActivateSite` field annotation to have the site instance
injected, and the annotated field can use any class that is extended or interface
that is implemented by your site.

For example, consider these service and service provider interfaces:

```java
public interface MyService {
    String serviceApi();
}
```

```java
public interface MyServiceProvider {
    MyService getMyService();
}
```

Now your site could be:

```java
public class HelloDependencyInjection extends Site implements MyServiceProvider {
    final MyService service;

    public HelloDependencyInjection(MyService service) {
        this.service = service;
    }

    public MyService getMyService() {
        return service;
    }
    
    // ...
}
```

A `ServiceUser` element could then be implemented as such:

```java
public class ServiceUser implements Element {
    @ActiveSite MyServiceProvider provider;

    public void process(Context c) {
        c.print(provider.getMyService().serviceApi());
    }
}
```

Like in the hierarchical properties version, you can now pass in those
dependencies. For instance, consider this service implementation:

```java
public class HelloService implements MyService {
    @Override
    public String serviceApi() {
        return "Hello World";
    }
}
```

Your `main` method can then be written as such:

```java
public class HelloDependencyInjection extends Site {
    // ...

    public static void main(String[] args) {
        new Server()
            .start(new HelloDependencyInjection(new HelloService()));
    }
}

```

When running a test, this could be different, for example:

```java
var m = new MockConversation(new HelloDependencyInjection(new MyService() {
    public String serviceApi() {
        return "Test Service";
    }
}));

m.doRequest("/service");
```

## DI with element suppliers

Finally, you can manually inject anything you want into element instances with
element suppliers in your route definitions.

For instance, consider this element:

```java
public class ServiceUser implements Element {
    final MyService service;

    public ServiceUser(MyService service) {
        this.service = service;
    }

    public void process(Context c) {
        c.print(service.serviceApi());
    }
}
```

Your site could set up the `/service` route with a `Supplier` lambda that
creates a new `ServiceUser` for each request and passes the `service` to the
element's constructor.

```java
public class HelloDependencyInjection extends Site {
    final MyService service;
    
    public HelloDependencyInjection(MyService service) {
        this.service = service;
    }
    
    public void setup() {
        get("/service", () -> new ServiceUser(service));
    }
    
    public static void main(String[] args) {
        new Server().start(new HelloDependencyInjection(new HelloService()));
    }
}
```

When running a test, the exact same code as the previous example could be used.

Element suppliers allow even more control over the instantiation of your
elements, for instance if you don't want to use constructor-based injection,
but setter-based injection instead. You could re-write the previous code
like this for instance:


```java
public class ServiceUser implements Element {
    MyService service;

    public void setMyService(MyService service) {
        this.service = service;
    }

    public void process(Context c) {
        c.print(service.serviceApi());
    }
}
```

```java
public class HelloDependencyInjection extends Site {
    final MyService service;
    
    public HelloDependencyInjection(MyService service) {
        this.service = service;
    }
    
    public void setup() {
        get("/service", () -> {
            var element = new ServiceUser();
            element.setMyService(service);
            return element;
        });
    }
    
    public static void main(String[] args) {
        new Server().start(new HelloDependencyInjection(new HelloService()));
    }
}
```

> **TIP** : You can find a [complete example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloDependencyInjection.java)
of these dependency injection techniques in the RIFE2 GitHub repository.

---

*Next learn more about [Bidirectional Templates](Bidirectional-Templates)*