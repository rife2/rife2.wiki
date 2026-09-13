## Create a new project with Gradle

To start with Gradle, create a new directory and initialize a project.

```console
mkdir hello
cd hello
gradle init
# choose the following options:
#   1. Application
#   1. Java
#   target Java version - minimum 17
#   default project name
#   1. Single application project
#   1. Kotlin
#   4. JUnit Jupiter
#   new APIs and behavior - no
```

Edit `app/build.gradle.kts`, name your app's archive, version it and set up the
RIFE2 Gradle plugin:

```kotlin
plugins {
    application
    id("com.uwyn.rife2") version "1.3.0"
}

rife2 {
    version.set("1.10.1")
}

version = 1.0
base {
    archivesName.set("hello")
}

// ...

dependencies {
    testImplementation(libs.junit.jupiter)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    // I removed the com.google.guava:guava dependency that Gradle added
}

application {
    mainClass.set("hello.AppSite")
}
// ...
```

> **NOTE:** the RIFE2 Gradle plugin relies on the `application` plugin, applied
> before the RIFE2 plugin, and the availability of a `mainClass` property. Make
> sure to set this in case you're integrating RIFE2 into an existing application

## Create a RIFE2 Hello World web application

Create the file `app/src/main/java/hello/AppSite.java` with:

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

## Run it standalone

Compile the project and start the server:

```console
gradle run
```

## Visit your web application

Open [http://localhost:8080/hello](http://localhost:8080/hello) in your browser.

> **NOTE:** The RIFE2 [GitHub template repository](https://github.com/rife2/rife2-gradle-hello)
> already has everything set up to a Hello World application with Gradle.

---
*Next learn about [Deployment](Deployment-Gradle)*