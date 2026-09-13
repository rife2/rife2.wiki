While it's possible to run a RIFE2 application with the embedded Jetty or Tomcat server
in production, it's quite likely that you might want to create a standard `war`
archive and deploy your application to another servlet container.

The good news is that you don't need to change anything to your code at all!

RIFE2 provides a standard filter implementation that takes a `Site` class name
as its parameter.

## Hello World deployment descriptor

In order to deploy the [Hello World application](Getting-Started-Bld), all you need
is a configured `web.xml` deployment descriptor.

As you can see below, the `rifeSiteClass` init parameter has been set to the
`hello.AppSite` class name, which will be instantiated by the `RifeFilter` as
your web application is deployed.

```xml
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
         version="6.0">
    <filter>
        <filter-name>RIFE2</filter-name>
        <filter-class>rife.servlet.RifeFilter</filter-class>
        <init-param>
            <param-name>rifeSiteClass</param-name>
            <param-value>hello.AppSite</param-value>
        </init-param>
    </filter>

    <filter-mapping>
        <filter-name>RIFE2</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>
</web-app>
```

## Bld already set this up

You already have this file in your generated application, it's located at
`src/main/webapp/WEB-INF/web.xml`.

To create the war archive for deployment, all you have to do is type:

```console
./bld war
```

Your `war` archive will be available at `build/dist/app-0.1.0.war`.

## Create an UberJar

Another popular way of deploying a web application is by creating an UberJar.
This is a single executable jar archive that contains everything that is
necessary to run your application, including the dependencies and resources.

`bld` provides support for creating an UberJar out of the box.

Simply use the following `bld` command:

```console
./bld uberjar
```

You'll find the UberJar at `build/dist/app-0.1.0-uber.jar` and to run it,
type the following:

```console
java -jar build/dist/app-0.1.0-uber.jar
```

---

*Next learn more about [Static Resources](Static-Resources-Bld)*