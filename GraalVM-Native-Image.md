RIFE2 web applications can be compiled into native executables with
[GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/).
A native RIFE2 hello world with the embedded Jetty server starts up and
serves its first request in tens of milliseconds.

The RIFE2 jar contains the native-image configuration of the framework
itself under `META-INF/native-image`, which `native-image` will
automatically pick up from the classpath. It registers RIFE2's own
precompiled templates and the classes that it loads through reflection,
and it's regenerated from the actual template resources every time the
RIFE2 jar is built.

## Precompiling templates

RIFE2 normally compiles templates to bytecode at runtime, which isn't
possible inside a native image. Your templates will thus have to be
precompiled into classes that are included in the image. With `bld`, the
`precompile` operation takes care of this, but you can also precompile
templates directly with the template deployer:

```console
java -cp "rife2.jar:templates" rife.template.TemplateDeployer -verbose -t html -d classes templates
```

Since the precompiled template classes are instantiated through
reflection, each one also needs a reflection entry. The tracing agent
below will automatically capture these for the templates that your
application actually uses.

## Capturing the application's configuration

Your application also uses reflection itself, for its precompiled
templates and for the beans that are filled from parameters or serialized
to JSON. You can capture all of that with GraalVM's tracing agent, by
running your application on the JVM and exercising its routes:

```console
java -agentlib:native-image-agent=config-output-dir=config -cp "..." MySite
```

Then copy the captured configuration into the classes of your
application, in a subdirectory of its own, so that it's automatically
picked up together with RIFE2's configuration:

```console
cp config/* classes/META-INF/native-image/my-app/
```

Templates can generate a URL, a form action or form inputs for a route by
name, with the `{{v route:events/}}`, `{{v route:action:save/}}` and
`<!--v route:inputs:save/-->` [filtered tags](Filtered-Template-Tags).
These look up the route through reflection on the field with that name in
your site, so access to that field has to be registered for the native
image. The tracing agent will record it as long as the page that uses the
tag is rendered during the run, which is another reason to exercise every
route. When the agent run never renders a page with a named route tag, the
tag is missed and resolving it in the native image will fail at run time.
Tags that target the current route, like `<!--v route:inputs:/-->` with an
empty name, don't use reflection and will always work.

The agent also misses the static files that are served from the
classpath with `staticUberJarResourceBase("webapp")`, since Jetty reads
them through the file system of the jar instead of through the class
loader, and without them the native executable won't start. You can
include them with a resource pattern for the base directory that you
provide. Put this resource configuration in a subdirectory of its own,
since copying the configuration of a new agent run would otherwise
overwrite it, for instance in `classes/META-INF/native-image/my-app-static/resource-config.json`:

```json
{
  "resources": {
    "includes": [
      { "pattern": "\\Qwebapp/\\E.*" }
    ]
  }
}
```

## Building the executable

```console
native-image --no-fallback -cp "rife2.jar:jakarta.servlet-api.jar:jetty jars:classes" -o my-app MySite
```

The resulting executable is self-contained and will directly start the
embedded server.

If your site draws or scales images, for instance when the
[content management framework](Content-Management-Framework) imports them,
start the executable with `-Djava.awt.headless=true`, and do the same for
the tracing agent run. On a Mac, image drawing fails in a native image
without it. Giving the property to `native-image` doesn't help, since it
only applies while the image is built.

## Inside an app

A site can also be built into a shared library that an iOS, macOS,
visionOS, Android or Linux app links, which answers its web view without a server.
`rife.nativeapp` has the C functions that the app calls, and
[rife2-native-app](https://github.com/rife2/rife2-native-app) has the code of
the apps and a bld extension that builds the library and checks it. The
[Site Runner](Site-Runner) page describes how a site runs like that.

> **NOTE:** running a site inside an app is available as of RIFE2 v1.11.

## Ahead-of-time instrumentation

[Continuations](Continuations), the
[workflow engine](Workflow-Continuations), meta-data merging and
lazy-loading normally rely on the java agent, which instruments classes
while they're being loaded. This isn't possible in a native image, so you
can apply the same transformations ahead of time to the compiled classes
instead:

```console
java -cp "rife2.jar:classes" rife.instrument.InstrumentationDeployer -verbose -d classes classes
```

The deployer applies the same transformations in the same order as the
agent, and leaves the classes that don't use any of these capabilities
untouched. It also writes the GraalVM reflection configuration for the
continuation entry methods next to the instrumented classes. Classes that
were already instrumented won't be changed again, so the agent can still
be active at run time, for instance during development. Classes that were
instrumented ahead of time also make the agent unnecessary for regular
JVM deployments.

> **NOTE:** classes with lazy-loading or meta-data merging that were already
> instrumented are left unchanged as of RIFE2 v1.11.

## What is supported

Routing, bidirectional templates with their filtered tags, the embedded
Jetty and Tomcat servers, server-sent events, JSON, out-of-container
tested application logic, and, with ahead-of-time instrumentation,
web engine continuations, the workflow engine, meta-data merging and
lazy-loading all work in a native image. The content of your templates
is fixed when you build the image though, so the modification checks that
reload changed templates during development aren't active.

> **NOTE:** a native image turns these checks off by itself as of RIFE2 v1.11.

Templates that are supplied at run time, through a memory or database
[resource store](Resource-Abstraction) that is configured as the template
resource finder, aren't supported, since compiling them would define
classes at run time. The database features load their driver classes for
each database through reflection, and the tracing agent run will capture
the ones that your application uses.

---

*Next learn more about [IntelliJ IDEA Plugin](IntelliJ-IDEA-Plugin)*
