<p align="center"><img src="https://github.com/gbevin/rife2/raw/main/rife2_logo.png" width="200"></p>

# Welcome

RIFE2 is a full-stack, no-declaration, framework to quickly and effortlessly
create web applications with modern Java.

RIFE2 is built on the foundations of the original RIFE framework that was
popular from 2002-2010. Since then, the world and Java have changed and many of
the original RIFE APIs can finally be replaced with pure Java, no-XML, no-YAML,
leaving only type-safe expressive code.  

# Getting Started

> **NOTE:** I recommend going through this manual in order, building out your
> project step-by-step to understand all the details. You can however also use
> the RIFE2 [GitHub template repository](https://github.com/gbevin/rife2-hello)
> to bootstrap your project and start coding immediately.

## Create a new project

I prefer the [Gradle](https://gradle.org) build tool, so that what I will focus on.

It should be easy to adapt these instructions to other build tools like Maven or Ivy.

Create a new directory and initialize a Gradle project.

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

Edit `app/build.gradle.kts`, name your app's archive, version it and setup the
RIFE2 Gradle plugin:

```kotlin
plugins {
    application
    id("com.uwyn.rife2") version "1.0.6"
}

rife2 {
    version.set("1.4.0")
}

version = 1.0

base {
    archivesName.set("hello")
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.junit.jupiter:junit-jupiter:5.9.1")
    // I remove the com.google.guava:guava dependency that Gradle added
}

application {
    mainClass.set("hello.App")
}

tasks.named<Test>("test") {
    useJUnitPlatform()
}
```

> **NOTE:** the RIFE2 Gradle plugin relies on the `application` plugin and the
> availability of a `mainClass` property. Make sure to set this in case you're
> integrating RIFE2 into an existing application

## Create a RIFE2 Hello World web application

Change the file `app/src/main/java/hello/App.java` into:

```java
package hello;

import rife.engine.*;

public class App extends Site {
    public void setup() {
        get("/hello", c -> c.print("Hello World"));
    }

    public static void main(String[] args) {
        new Server().start(new App());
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

---
*Next learn about [Deployment](Deployment)*