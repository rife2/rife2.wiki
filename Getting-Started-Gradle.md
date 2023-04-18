## Create a new project with Gradle

To start with Gradle, create a new directory and initialize a project.

```shell
mkdir hello
cd hello
gradle init
# choose the following options:
#   2. application
#   3. java
#   1. no - only one
#   2. Kotlin DSL
#   no new APIs
#   4. JUnit Jupiter
#   default project name
#   default package name
```

Edit `app/build.gradle.kts`, name your app's archive, version it and set up the
RIFE2 Gradle plugin:

```kotlin
plugins {
    application
    id("com.uwyn.rife2") version "1.0.8"
}

rife2 {
    version.set("1.5.22")
}

version = 1.0
base {
    archivesName.set("hello")
}

// ...

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.9.1")
    // I removed the com.google.guava:guava dependency that Gradle added
}

application {
    mainClass.set("hello.AppSite")
}
// ...
```

> **NOTE:** the RIFE2 Gradle plugin relies on the `application` plugin and the
> availability of a `mainClass` property. Make sure to set this in case you're
> integrating RIFE2 into an existing application

## Create a RIFE2 Hello World web application

Change the file `app/src/main/java/hello/AppSite.java` into:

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

```shell
gradle run
```

## Visit your web application

Open [http://localhost:8080/hello](http://localhost:8080/hello) in your browser.

> **NOTE:** The RIFE2 [GitHub template repository](https://github.com/rife2/rife2-gradle-hello)
> already has everything set up to a Hello World application with Gradle.

---
*Next learn about [Deployment](Deployment-Gradle)*