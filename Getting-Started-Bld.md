## Install bld

RIFE2's [build tool `bld`](https://rife2.com/bld) is fully self-contained in its own jar.

It's not required to install `bld` because it can be launched by executing the
bld jar as such:

```console
java -jar bld-3.0.1.jar
```

Alternatively, if you want to have `bld` easily accessible from your shell,
you can also install it with Homebrew:

```console
brew install rife2/tools/bld
```

Or with SDKMAN!:

```console
sdk install bld
```

You can also download the `bld-3.0.1.zip` archive from the
[latest release](https://github.com/rife2/bld/releases/latest) and
change your environment so that the `bin` directory is added to your `PATH`.

Typing `java -jar bld-3.0.1.jar` or `bld` is interchangeable, they
take the same arguments. These instructions will focus on `bld` for convenience.

## Create your application

To create a new application with the package `hello` and the name `app`,
simply type:

```console
bld create-rife2 hello app
```

Everything required to run and test your RIFE2 application was already
configured by `bld` and the necessary jar files were automatically downloaded.

Change into your newly created application directory by typing:

```console
cd app
```

## Take a look at the build file

RIFE2's `bld` fully leverages Java for your build process, you can read about it
in more detail in the [dedicated `bld` manual](https://github.com/rife2/bld/wiki). For now,
please note that your build logic is located at `src/bld/java/hello/AppBuild.java`.

## A RIFE2 Hello World web application

The file `src/main/java/hello/AppSite.java` contains code to help you get
started. The generated example is a little further along than the initial
steps of this tutorial. You'll catch up quickly, just keep reading.

As a starting point, below is the simplest possible RIFE2 Hello World
application, we'll build upon it to arrive at the code that `bld` has generated
for you.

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

> **NOTE:** Feel free to replace `AppSite.java` with the example above to follow
> along, in case you want to be actively involved while this tutorial catches
> up.

## Run it standalone

Compile the project and start the server:

```console
./bld compile run
```

While developing, `./bld dev` runs it instead and keeps it running: your
changes are compiled as you save them, the application restarts and the
browser reloads, see [Hot Reload](Hot-Reload).

> **NOTE:** the `dev` command is available as of bld v3.1.0 and RIFE2 v1.11.0.

## Visit your web application

Open [http://localhost:8080/hello](http://localhost:8080/hello) in your browser.

---
*Next learn about [Deployment](Deployment-Bld)*