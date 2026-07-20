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
precompiled into classes that are included in the image. With `bld` this
is what the `precompile` operation does; templates can also be
precompiled directly with the template deployer:

```console
java -cp "rife2.jar:templates" rife.template.TemplateDeployer -verbose -t html -d classes templates
```

Since the precompiled template classes are instantiated reflectively,
each one also needs a reflection entry. The tracing agent below captures
these automatically for the templates the application actually uses.

## Capturing the application's configuration

The application's own reflective usage — its precompiled templates, and
beans that are filled from parameters or serialized to JSON — is captured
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

## Building the executable

```console
native-image --no-fallback -cp "rife2.jar:jakarta.servlet-api.jar:jetty jars:classes" -o my-app MySite
```

The resulting executable is self-contained and starts the embedded
server directly.

## What is supported

Routing, bidirectional templates with their filtered tags, the embedded
Jetty and Tomcat servers, server-sent events, JSON, and out-of-container
tested application logic all work in a native image. Template content is
fixed at build time: the modification checks that reload changed
templates during development are inactive.

[Continuations](Continuations) and the
[workflow engine](Workflow-Continuations) are not supported in native
images, since they instrument bytecode at run time. Templates that are
supplied at run time — through a memory or database
[resource store](Resource-Abstraction) configured as the template
resource finder — aren't supported either, since compiling them would
also define classes at run time. Database-backed features load their
per-database driver classes reflectively; the tracing agent run captures
the ones the application uses.

---

*Next learn more about [IntelliJ IDEA Plugin](IntelliJ-IDEA-Plugin)*
