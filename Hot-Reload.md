RIFE2's reloader shows your code changes in the browser, so that you don't
have to stop and start your application. It runs your application in a separate JVM,
watches its compiled classes, restarts it as soon as they change, and makes
the browser reload the page once the new version is up. Changes to templates,
resource bundles and static files don't need a restart, since the running
application picks them up and only the browser reloads.

> **NOTE:** hot reload is available as of RIFE2 v1.11, and the `dev`
> command of `bld` as of v3.1.0.

## Running with bld

Web projects that use RIFE2's [`bld`](https://github.com/rife2/bld/wiki) have
a `dev` command:

```console
./bld dev
```

It compiles the main sources, starts your application through the reloader
and keeps watching the sources. Each time you save a Java file, the sources
are compiled again, the application restarts with the new classes, and the
browser reloads. Saving a template or a file in your `webapp` directory only
reloads the browser. The console tells you which files caused what, and where
the application is running.

When the sources don't compile at the start, the errors are printed and the
command stops, since there's no application to run yet. Later on, a failed
compilation prints its errors and the application keeps running with its
previous classes until the sources compile again.

Arguments for your application go after `--args=`, in quotes when there are
several:

```console
./bld dev --args="--demo --locale=fr"
```

Press `control+c` to stop. The site is destroyed as usual, except on Windows,
where the application is ended forcibly and its `destroy()` methods don't run.

A restart starts your application from scratch, so what it only keeps in
memory is gone, like the logins of `MemorySessionValidator`.
[Keeping logins across restarts](Protected-Routes#keeping-logins-across-restarts)
shows how to keep them in a database.

When you update to a newer RIFE2 snapshot, use `./bld download purge`, so that
the previous jar doesn't stay on the classpath next to the new one.

## What restarts and what reloads

The reloader watches the directories on the classpath for class files whose
contents changed, and for ones that are added or removed, and restarts the application once they stop
changing, so that a build that writes many class files leads to one restart.
Under `bld`, the application restarts after each compilation that succeeded
instead, so the classes of a failed compilation are never used, and compiling
with another tool doesn't restart it.

Classes that are only in a jar aren't watched, so run your application from its
compiled classes while developing, like `bld` does.

The running application watches the directories of the classpath for templates
and resource bundles, which RIFE2 already reloads when they change. It also
watches the static resource base of the embedded [Jetty](Static-Resources-Bld)
server or the doc base of the embedded [Tomcat](Tomcat-Configuration) server
when one is set, and reloads the browser once a file there stops changing.

## The reload script

The pages that your application renders get a small script. It opens a
[server-sent events](Server-Sent-Events) stream to the application, and
reloads the page when the application has restarted or when a template,
resource bundle or static file changed. The script goes before the closing
`</body>` tag, or at the end of a page without one. Responses that aren't HTML
pages don't get it, and neither do the responses to [htmx](htmx-Support)
fragment requests and responses with a fixed content length.

When you want to decide where the script goes, place it with the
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

The value renders the script when the application runs under the reloader, and
nothing otherwise, so the tag can stay in your templates.

The stream is at `/__rife__/reload`. The `/__rife__/` prefix is reserved for
RIFE2 itself, and a route under it logs a warning when the site starts. Files that the
servlet container serves directly, from the static resource base for instance,
don't go through RIFE2 and don't get the script.

The stream only opens for an application that the reloader launched, so a
system property left in a deployment can't turn it on.

## Debugging

Pass `--debug` to the `dev` command to debug the application on port 5005, or
`--debug=PORT` for another port:

```console
./bld dev --debug
```

The reloader checks whether a debugger is already listening on that port:

* When a debugger listens on the port, the application connects to it after
  every restart and starts suspended, so that breakpoints in the setup of your
  site are reached too. You only start the listening debugger once.
* When nothing listens on the port, the application listens for a debugger,
  and you attach it again after each restart.

To make IntelliJ IDEA listen for the application, create a *Remote JVM Debug* run configuration, set
its debugger mode to *Listen to remote JVM*, keep port 5005 and check *Auto
restart*, so that it listens again after each session. Start it with the debug
button, then run `./bld dev --debug`.

In Eclipse, create a *Remote Java Application* debug configuration with the
connection type *Socket Listen*, port 5005 and a connection limit of 0, so
that it keeps accepting connections. Start it, then run `./bld dev --debug`.

The console says which of the two it chose. When the application exits right
after it connected, something that isn't a debugger holds the port, so pick
another port or stop what listens there.

> **NOTE:** an application that is paused in the debugger can't react to a
> restart. The reloader waits two seconds and then ends it forcibly, so resume
> the debugger before saving if you want its `destroy()` methods to run.

## Running the reloader without bld

The reloader is a regular class in the RIFE2 jar, so any build tool can use it.
Launch it with the JVM options and the classpath of your application, followed
by the main class of your application and its arguments:

```console
java -cp [classpath] rife.engine.Reloader com.example.AppSite [arguments]
```

The application runs from the classpath, so an application that runs as a
module isn't supported.

Add `-Drife.reload.debug` or `-Drife.reload.debug=PORT` to debug the
application like above. The application gets the JVM options of the reloader,
except for debugging options, which only one JVM can use at a time. The options
from the `JDK_JAVA_OPTIONS`, `JAVA_TOOL_OPTIONS` and `_JAVA_OPTIONS`
environment variables aren't passed on either, since the application's JVM
reads those itself.

The reloader ends shortly after the process that started it, so a build tool
or an IDE that is killed doesn't leave your application running. When you start
it from a shell, closing that shell stops it too, even with `nohup` or
`disown`.

The reloader doesn't compile anything, that's up to your build tool. With
Gradle, for instance, `gradle -t classes` in another terminal keeps the classes
up to date while the reloader restarts the application each time they change.

A build tool that knows when a compilation succeeded can tell the reloader,
with `-Drife.reload.trigger=FILE`. The application then only restarts when that
file changes, so the build tool touches it after each compilation that
succeeded and leaves it alone after one that failed. The file doesn't have to
exist when the reloader starts. `bld` does this.

---

*Next learn more about [Routing](Routing)*
