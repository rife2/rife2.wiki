RIFE2 web applications can be compiled into native executables with
[GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/).
A native RIFE2 hello world with the embedded Jetty server starts up and
serves its first request in tens of milliseconds.

The RIFE2 jar ships the native-image configuration for the framework
itself under `META-INF/native-image`, which `native-image` picks up
automatically from the classpath. It registers the framework's internal
precompiled templates and its reflectively loaded classes, and is
regenerated from the actual template resources at every build of the
RIFE2 jar.

## Precompiling templates

RIFE2 normally compiles templates to bytecode at runtime, which isn't
possible inside a native image. Templates therefore have to be
precompiled into classes that are included in the image. With `bld`, the
`precompile` operation takes care of this. Templates can also be
precompiled directly with the template deployer:

```console
java -cp "rife2.jar:templates" rife.template.TemplateDeployer -verbose -t html -d classes templates
```

Since the precompiled template classes are instantiated reflectively,
each one also needs a reflection entry. The tracing agent below captures
these automatically for the templates the application actually uses.

## Capturing the application's configuration

The application's own reflective usage, its precompiled templates and the
beans that are filled from parameters or serialized to JSON, is captured
with GraalVM's tracing agent by running the application on the JVM and
exercising its routes:

```console
java -agentlib:native-image-agent=config-output-dir=config -cp "..." MySite
```

Copy the captured configuration into the application's classes under a
dedicated subdirectory, so that it's picked up automatically alongside
RIFE2's own:

```console
cp config/* classes/META-INF/native-image/my-app/
```

Templates that generate a URL, a form action or form inputs for a route
by name, with the `{{v route:events/}}`, `{{v route:action:save/}}` and
`<!--v route:inputs:save/-->` [filtered tags](Filtered-Template-Tags), look
the route up by reflecting on the field of that name in your site, so that
field access has to be registered for the native image. The tracing agent
records it as long as the page that uses the tag is rendered during the
run, which is another reason to exercise every route. A named route tag on
a page that the agent run never renders is missed, and resolving it in the
native image then fails at run time. Tags that target the current route,
like `<!--v route:inputs:/-->` with an empty name, don't reflect and always
work.

Static files that are served from the classpath with
`staticUberJarResourceBase("webapp")` are also missed by the agent, since
Jetty reads them through the jar's file system instead of through the class
loader. Without them, the native executable doesn't start. Include them
with a resource pattern for the base directory you pass. Put it in a
subdirectory of its own, since copying a new agent run's configuration
would otherwise overwrite it, for instance in
`classes/META-INF/native-image/my-app-static/resource-config.json`:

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

The resulting executable is self-contained and starts the embedded
server directly.

## Ahead-of-time instrumentation

[Continuations](Continuations), the
[workflow engine](Workflow-Continuations), meta-data merging and
lazy-loading normally rely on the java agent instrumenting classes while
they are being loaded, which isn't possible in a native image. The same
transformations can be applied ahead of time to the compiled classes:

```console
java -cp "rife2.jar:classes" rife.instrument.InstrumentationDeployer -verbose -d classes classes
```

The deployer applies the same transformations in the same order as the
agent, leaves classes that don't use any of these capabilities untouched,
and writes the GraalVM reflection configuration for the continuation
entry methods next to the instrumented classes. Instrumenting already
instrumented classes makes no changes, so the agent can still be active
at run time, for instance during development, and ahead-of-time
instrumented classes also make the agent unnecessary for regular JVM
deployments.

## What is supported

Routing, bidirectional templates with their filtered tags, the embedded
Jetty and Tomcat servers, server-sent events, JSON, out-of-container
tested application logic, and, with ahead-of-time instrumentation,
web engine continuations, the workflow engine, meta-data merging and
lazy-loading all work in a native image. Template content is fixed at
build time: the modification checks that reload changed templates during
development are inactive.

Templates that are supplied at run time, through a memory or database
[resource store](Resource-Abstraction) that is configured as the template
resource finder, aren't supported, since compiling them would define
classes at run time. Database-backed features load their per-database
driver classes reflectively; the tracing agent run captures the ones the
application uses.

---

*Next learn more about [IntelliJ IDEA Plugin](IntelliJ-IDEA-Plugin)*
