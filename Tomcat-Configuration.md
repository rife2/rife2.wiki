RIFE2 is using Jetty as its default embedded server, switching to Tomcat is pretty easy.

### Web Application with Jetty

A typical web application configuration might look something like:


```java
package hello;

import rife.engine.*;

public class AppSite extends Site {
    public void setup() {
        get("/hello", c -> c.print("Hello World"));
    }

    public static void main(String[] args) {
        new Server().start(new AppSite());
    }
}
```

The main method would start Jetty by default.

### Web Application with Tomcat

A new project only includes the Jetty dependencies, so first add Tomcat's to
the same scope, for example with `bld`:

```java
scope(standalone)
    .include(dependency("org.apache.tomcat.embed", "tomcat-embed-core", version(11,0,25)))
    .include(dependency("org.apache.tomcat.embed", "tomcat-embed-jasper", version(11,0,25)));
```

Then change the main method as follows:

```java
    public static void main(String[] args) {
        new TomcatServer()
           .addWebapp("src/main/webapp")
           .start(new AppSite());
    }
```

Tomcat will now start by default.

---

*Next learn more about [Hosting](Hosting)*