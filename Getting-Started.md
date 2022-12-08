<p align="center"><img src="https://github.com/gbevin/rife2/raw/main/rife2_logo.png" width="200"></p>

# Welcome

RIFE2 is a full-stack, no-declaration, framework to quickly and effortlessly create web applications with modern Java.

RIFE2 is built on the foundations of the original RIFE framework that was popular from 2002-2010.
Since then, the world and Java have changed and many of the original RIFE APIs can finally be replaced with pure Java, no-XML, no-YAML, leaving only type-safe expressive code.  

# Getting Started

## Create a new project and add the RIFE2 dependency

I prefer the Gradle build tool, so that what I will focus on.

It should be easy to adapt these instructions to other build tools like Maven or Ivy.

```shell
gradle init
```

Edit `settings.gradle.kts` and add the RIFE2 dependency (provided you're using the Kotlin DSL):

```kotlin
implementation("com.uwyn.rife2:rife2:0.5.8")
```

```xml
<dependency>
    <groupId>com.uwyn.rife2</groupId>
    <artifactId>rife2</artifactId>
    <version>0.5.8</version>
</dependency>
```

## Create a RIFE2 Hello World web application

Create the file `HelloWorld.java`:

```java
import rife.engine.*;

public class HelloWorld extends Site {
    public void setup() {
        get("/hello", c -> c.print("Hello World"));
    }

    public static void main(String[] args) {
        new Server().start(new HelloWorld());
    }
}
```

## Run it standalone after adding the Jetty server

Edit `settings.gradle.kts`, set the main class and add the Jetty dependencies:

```kotlin
application {
    mainClass.set("HelloWorld")
}

dependencies {
    implementation("com.uwyn.rife2:rife2:0.5.8")
    runtimeOnly("org.eclipse.jetty:jetty-server:11.0.12")
    runtimeOnly("org.eclipse.jetty:jetty-servlet:11.0.12")
}
```

Compile the project and start the server:

```shell
gradle run
```

## Visit your web application

Open [http://localhost:8080/hello](http://localhost:8080/hello) in your browser.