Your build configuration also happens in Java. `bld` has a base `Project` class
that is used by the blank template, and a `WebProject` that is used for RIFE2.
The only real difference is that the web project has support for the `webapp`
directory and war archive creation, the rest is identical.

The build class that `bld` creates will extend either of these project classes,
and the blank project is already configured for testing with JUnit. So let's
take an even bigger step back and construct a build file from scratch without
any dependencies.

## Bare-bones `bld` project

When using plain Java and no external libraries, this is what a `bld` file
located at `src/bld/java/com/example/MyappBuild.java` could look like:

```java
package com.example;

import rife.bld.Project;

public class MyappBuild extends Project {
    public MyappBuild() {
        pkg = "com.example";                  // the root Java package of your project
        name = "Myapp";                       // the name of your project
        mainClass = "com.example.MyappMain";  // the fully qualified main class of your project
        version = version(0,1,0);             // your project's version
    }

    public static void main(String[] args) {
        new MyappBuild().start(args);         // kick off bld and pass it your CLI arguments
    }
}
```

The [project structure](Bld-Project-Creation) that `bld` creates is what
`Project` is set up to use by default. Just by organizing your files in the
appropriate locations, they can be compiled, packaged, ran, ...

For instance, your main class in `src/main/java/com/example/MyappMain.java` could be:

```java
package com.example;

public class MyappMain {
    public String getMessage() {
        return "Hello World!";
    }

    public static void main(String[] args) {
        System.out.println(new MyappMain().getMessage());
    }
}
```

Now you can type:

```shell
./bld compile run
```

but also:

```shell
./bld compile jar
./bld compile uberjar
./bld compile clean
```

All very convenient commands even if you don't use any dependencies.

Let's continue and add a test, not using a testing framework.

For instance, create `src/test/java/com/example/MyappTest.java`:

```java
package com.example;

public class MyappTest {
    void verifyHello() {
        if (!"Hello World!".equals(new MyappMain().getMessage())) {
            throw new AssertionError();
        }
    }

    public static void main(String[] args) {
        new MyappTest().verifyHello();
    }
}
```

You also need to tell `bld` what the main class is for test execution, in this
case:

```java
// ...
public class MyappBuild extends Project {
    public MyappBuild() {
        // ...
        testToolMainClass = "com.example.MyappTest";  // the main class of your test tool
    }
    // public static void main ...
}
```

Now you can type:

```shell
./bld compile test
```

## Add some dependencies

**WIP**

---

*Next learn more about [RIFE2 Requirements](Requirements)*