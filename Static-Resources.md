RIFE2's main intent is to generate content and responses to interactions for
dynamic web application resources.

Most web applications are however a combination of dynamic resources and static
resources like images, CSS stylesheets, JavaScript files, fonts, videos, audio,
... Since RIFE2 runs inside regular Java servlet containers like [Jetty](https://www.eclipse.org/jetty/)
or [Tomcat](https://tomcat.apache.org), you can leverage the static file
handling that is already implemented.

## Leverage the servlet container

In the previous section about [deployment](Deployment), you set up a war
subproject that points to `../app/src/main/webapp` as the webapp directory.
All you need to do, it to create this directory in your project at
`app/src/main/webapp` from the root onwards (the previous one was a relative
path inside the `war` project). Once that's created, you can organize it with
any static file you need.

For instance:

```
├── app/
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   ├── resources/
│       │   └── webapp/
│       │       ├── css/
│       │       │   └── main.css
│       │       ├── images/
│       │       │   ├── logo.png
│       │       │   └── photo.jpg
│       │       ├── js/
│       │       │   └── main.js
│       │       ├── favicon.ico
│       │       └── robots.txt
│       └── test/
│           ├── java/
│           └── resources/
├── war/
│   └── src/
│       └── web.xml
```

All that's now left to do, is to tell the RIFE2 embedded web server to use that
same directory when you run your application that way:

```java
public class App extends Site {
    // ...
    
    public static void main(String[] args) {
        new Server()
            .staticResourceBase("src/main/webapp")
            .start(new App());
    }
}
```

## Configure the pass-through types

The reason why the approach above works, is that RIFE2 is set up as a filter
and automatically passes through any request that matches a collection of 
suffixes.

This is the default list: 
> arj, avi, bmp, class, css, gif, gz, htc, htm, html, ico, jar, jpeg, jpg, js, 
> m4a, mp3, mp4, mpg, ogg, png, swf, ttf, otf, txt, wav, wma, z, zip

If you need to add more types or remove some, you can tweak this list yourself
by using `RifeConfig.engine().setPassThroughSuffixes()`

## Bundling resources into an UberJar

When you choose to deploy your application in an UberJar, you'll want to include
all the static resources also.

First, adapt your Gradle task to copy these resources into a temporary
directory, and then to include them with the `webapp` directory into your
UberJar. You can do this by editing `app/build.gradle.kts` as such:

```kotlin
// ...
tasks.register<Copy>("copyWebapp") {
    from("src/main/")
    include("webapp/**")
    into("$buildDir/webapp")
}

tasks.register<Jar>("uberJar") {
    dependsOn("jar")
    dependsOn("copyWebapp")
    archiveBaseName.set("hello-uber")
    duplicatesStrategy = DuplicatesStrategy.EXCLUDE
    manifest {
        attributes["Main-Class"] = "hello.AppUber"
    }
    val dependencies = configurations
        .runtimeClasspath.get()
        .map(::zipTree)
    from(dependencies, "$buildDir/webapp")
    with(tasks.jar.get())
}
```

You'll notice that the main class has changed in this version to
`hello.AppUber`. If you want to continue to run your application in development
mode with Gradle and also have the embedded Jetty container find the static
resources when they're included in a jar, you'll have to tell RIFE2 that the
static resource base is different.

The `app/src/main/java/hello/AppUber.java` file extends your existing site and
merely provides a main method that is configured for UberJar deployment:

```java
public class AppUber extends App {
    public static void main(String[] args) {
        new Server()
            .staticUberJarResourceBase("webapp")
            .start(new AppUber());
    }
}
```

Since the UberJar is likely intended for production deployment, you can further
configure the Jetty server in this class also, for instance by specifying a
hostname, port number, configuring the thread pool or even set up SSL.

> **NOTE:** The RIFE2 [GitHub template repository](https://github.com/gbevin/rife2-hello)
> already has everything set up to use static resources in your project.

---

*Next learn more about [Routing](Routing)*