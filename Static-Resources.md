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

---

*Next learn more about [Routing](Routing)*