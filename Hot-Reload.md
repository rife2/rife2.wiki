Seeing a code change in the browser used to take three steps by hand: stop
the application, start it again, reload the page. RIFE2's reloader does that
for you. It runs your application in a separate JVM, watches its compiled
classes, restarts it as soon as they change, and tells the browser to fetch
the page again once the new version is up. Changes to templates, resource
bundles and static files don't need a restart, the running application picks
those up by itself and only the browser is reloaded.

> **NOTE:** hot reload is available as of RIFE2 v1.11.0, and the `dev`
> command of `bld` as of v3.1.0.

## Running with bld

Web projects that use RIFE2's [`bld`](https://github.com/rife2/bld/wiki) have
a `dev` command:

```console
./bld dev
```

It compiles the main sources, starts your application through the reloader
and keeps watching the sources. Each time you save a Java file, the sources
are compiled again, the application restarts with the new classes and the
browser reloads. Saving a template or a file in your `webapp` directory only
reloads the browser. The console tells you which files caused what, and
where the application is running.

When the sources don't compile at the start, the errors are printed and the
command stops, since there is no application to run yet. Later on, a failed
compilation prints its errors and the application keeps running with its
previous classes until the sources compile again.

Arguments for your application go after `--args=`, quoted when there are
several:

```console
./bld dev --args="--demo --locale=fr"
```

Press `control+c` to stop. The application's site is destroyed as it
normally would be, except on Windows, where the application is ended
forcibly and its `destroy()` methods don't run.

## What restarts and what reloads

The reloader watches the directories on the classpath for class files that
are modified, added or removed. Once they stop changing, the application is
stopped and started again, so that a build which writes a batch of class
files leads to one restart.

Under `bld`, the application restarts after each compilation that succeeded
instead, so the classes of a compilation that failed are never picked up.
Compiling with another tool then doesn't restart it, since `bld dev` already
compiles your sources each time they change.

Everything else is handled while the application runs, because RIFE2 already
reloads templates and resource bundles from their sources when they change.
The running application watches the same directories for those changes, as
well as the static resource base of the embedded [Jetty](Static-Resources-Bld)
server or, when it's set, the doc base of the embedded
[Tomcat](Tomcat-Configuration) server, and reloads the browser when a file
in them settles.

> **NOTE:** the reloader restarts the application when its classes change,
> which is what it watches. Classes that are only in a jar aren't watched,
> so run your application from its compiled classes while developing, which
> is what `bld` does.

## The reload script

The pages that your application renders get a small script, which opens a
[server-sent events](Server-Sent-Events) stream to the application and
reloads the page when the application has restarted, or when a reload is
requested after a template, resource bundle or static file change. The script
is added before the closing `</body>` tag, or at the very end of a page
without one. Responses that aren't HTML pages are left alone, as are
[htmx](htmx-Support) fragment requests and responses with a fixed content
length.

When you'd rather decide where the script goes, place it yourself with the
`context:reloadScript` value:

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Hello</h1>
    <!--v context:reloadScript/-->
</body>
</html>
```

This value renders the script when the application runs under the reloader,
and renders nothing everywhere else, so the tag can stay in your templates.

The stream lives at `/__rife__/reload`. The `/__rife__/` prefix is reserved
for RIFE2's own endpoints, a route that you register under it logs a warning.
Files that the servlet container serves directly, for instance from the
static resource base, don't go through the engine and don't get the script.

The stream only opens for an application that the reloader itself launched,
a lingering system property in a deployment can't activate it.

## Debugging

Debugging has to work across restarts without any effort, otherwise it
wouldn't be used while developing. Pass `--debug` to the `dev` command to make
the application debuggable on port 5005, or `--debug=PORT` for another port:

```console
./bld dev --debug
```

The reloader then checks whether a debugger is already listening on that
port, and picks the mode that fits:

* **A debugger listens on the port:** the application connects to it after
  every restart and starts suspended, so that even breakpoints in the setup
  of your site are reached. This is the effortless mode, start the listening
  debugger once and every restart reconnects by itself.
* **Nothing listens on the port:** the application listens for a debugger to
  attach to it, and you attach again after each restart.

To set up the listening mode in IntelliJ IDEA, create a *Remote JVM Debug*
run configuration, set its debugger mode to *Listen to remote JVM*, keep port
5005 and check *Auto restart*, so that the configuration listens again after
each session ends. Start it with the debug button, then run `./bld dev --debug`.

In Eclipse, create a *Remote Java Application* debug configuration with the
connection type *Socket Listen*, port 5005 and a connection limit of 0, so
that it keeps accepting connections. Start it, then run `./bld dev --debug`.

The console confirms which mode was chosen. When the application exits right
after it connected, the port was held by something that isn't a debugger,
pick another port or stop whatever listens there.

> **NOTE:** when the application is paused in the debugger, it can't react
> to a restart. The reloader waits two seconds and then ends it forcibly, so
> resume the debugger before saving if you want its `destroy()` methods to run.

## Running the reloader without bld

The reloader is a regular class in the RIFE2 jar, so any build tool can use
it. Launch it with the JVM options and the classpath of your application,
followed by the application's main class and its arguments:

```console
java -cp [classpath] rife.engine.Reloader com.example.AppSite [arguments]
```

The application runs from the classpath, so applications that run as a
module aren't supported.

Add `-Drife.reload.debug` or `-Drife.reload.debug=PORT` to debug the
application in the same way as described above. The application receives the
JVM options of the reloader, apart from the ones that the JVM picked up from
the `JDK_JAVA_OPTIONS`, `JAVA_TOOL_OPTIONS` and `_JAVA_OPTIONS` environment
variables, which it picks up again by itself, and apart from debugging
options, which can only be used by one JVM at a time.

The reloader ends shortly after the process that started it, so that a build
tool or an IDE that is killed doesn't leave your application running. When you
start it from a shell, closing that shell stops it too, even when it was
started with `nohup` or detached with `disown`.

The reloader doesn't compile anything, that is the build tool's job. With
Gradle, for instance, `gradle -t classes` in another terminal keeps the
classes up to date while the reloader restarts the application each time
they change.

A build tool that knows when a compilation succeeded can tell the reloader
itself, with `-Drife.reload.trigger=FILE`. The application then only restarts
when that file changes, so the build tool touches it
after each compilation that succeeded and leaves it alone after one that
failed. The file doesn't need to exist when the reloader starts. This is what
`bld` does.

---

*Next learn more about [Routing](Routing)*
