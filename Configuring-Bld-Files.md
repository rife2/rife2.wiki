Your build configuration also happens in Java. `bld` has a base `Project` class
that is used by the blank template, and a `WebProject` that is used for RIFE2.
The only real difference is that the web project has support for the `webapp`
directory and war archive creation, the rest is identical.

The build class that `bld` creates will extend either of these project classes,
and the blank project is already configured for testing with JUnit. So let's
take an even bigger step back and construct a build file from scratch without
any dependencies.

First create a blank `bld` project:

```shell
bld create-blank com.example myapp
```

Then delete stuff to really strip it down to the bare-bones so that we can build
it up piece-by-piece:

```shell
rm -rf myapp/lib/test/* myapp/src/test/java/com/example/*
```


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
appropriate locations, they can be compiled, tested, ran, packaged, ...

> **NOTE**: while the default layout works perfectly fine, you can also
> relocate almost every directory if you prefer to do so, we'll get into that
> later.

Your main class in `src/main/java/com/example/MyappMain.java` already looks like
this, `bld` generated it to get you started:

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

Now, make sure the `myapp` project folder is your current directory, and you can
type:

```shell
./bld compile run
```

but also:

```shell
./bld jar
./bld uberjar
./bld clean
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

In order to make that test more informative, we could expand the Java code
and add progress reporting, but we could also use a testing framework.
`bld` is by default set up to use the JUnit 5 test tool, so let's go with that,
which mains we can delete the `testToolMainClass` line we just added.

```java
// ...
public class MyappBuild extends Project {
    public MyappBuild() {
        // testToolMainClass = "com.example.MyappTest";
    }
    // public static void main ...
}
```

Let's rewrite that test with JUnit:

```java
package com.example;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class MyappTest {
    @Test void verifyHello() {
        assertEquals("Hello World!", new MyappMain().getMessage());
    }
}
```

When you now compile, you'll get a bunch of compilation errors.

```shell
./bld compile
```
```
/Users/gbevin/Desktop/myapp/src/test/java/com/example/MyappTest.java:3: error: package org.junit.jupiter.api does not exist
import org.junit.jupiter.api.Test;
                            ^
/Users/gbevin/Desktop/myapp/src/test/java/com/example/MyappTest.java:4: error: package org.junit.jupiter.api does not exist
import static org.junit.jupiter.api.Assertions.*;
                                   ^
/Users/gbevin/Desktop/myapp/src/test/java/com/example/MyappTest.java:7: error: cannot find symbol
    @Test void verifyHello() {
     ^
  symbol:   class Test
  location: class com.example.MyappTest
/Users/gbevin/Desktop/myapp/src/test/java/com/example/MyappTest.java:8: error: cannot find symbol
        assertEquals("Hello World!", new MyappMain().getMessage());
        ^
  symbol:   method assertEquals(java.lang.String,java.lang.String)
  location: class com.example.MyappTest
```

This makes sense, because we don't have the libraries installed in `lib/test`
anymore. If you want, you can manually hunt down all the JUnit 5 libraries and
dependencies and put them in the `lib/test` directory. The `compile` command
will work fine after that. However, finding all those jar files is quite an
endeavour because they're split up in small projects that depend on each-other.

So, let's use `bld` to download them for us:

```java
package com.example;

import rife.bld.Project;
import java.util.List;
import static rife.bld.dependencies.Repository.*;
import static rife.bld.dependencies.Scope.*;

public class MyappBuild extends Project {
    public MyappBuild() {
        // ...
        repositories = List.of(MAVEN_CENTRAL);
        scope(test)
            .include(dependency("org.junit.jupiter", "junit-jupiter", version(5,9,2)))
            .include(dependency("org.junit.platform", "junit-platform-console-standalone", version(1,9,2)));
    }
    // public static void main ...
}
```

Now type:

```shell
./bld download
```
```
Downloading: https://repo1.maven.org/maven2/org/junit/jupiter/junit-jupiter/5.9.2/junit-jupiter-5.9.2.jar ... done
Downloading: https://repo1.maven.org/maven2/org/junit/jupiter/junit-jupiter-api/5.9.2/junit-jupiter-api-5.9.2.jar ... done
Downloading: https://repo1.maven.org/maven2/org/junit/jupiter/junit-jupiter-params/5.9.2/junit-jupiter-params-5.9.2.jar ... done
Downloading: https://repo1.maven.org/maven2/org/junit/jupiter/junit-jupiter-engine/5.9.2/junit-jupiter-engine-5.9.2.jar ... done
Downloading: https://repo1.maven.org/maven2/org/opentest4j/opentest4j/1.2.0/opentest4j-1.2.0.jar ... done
Downloading: https://repo1.maven.org/maven2/org/junit/platform/junit-platform-commons/1.9.2/junit-platform-commons-1.9.2.jar ... done
Downloading: https://repo1.maven.org/maven2/org/apiguardian/apiguardian-api/1.1.2/apiguardian-api-1.1.2.jar ... done
Downloading: https://repo1.maven.org/maven2/org/junit/platform/junit-platform-engine/1.9.2/junit-platform-engine-1.9.2.jar ... done
Downloading: https://repo1.maven.org/maven2/org/junit/platform/junit-platform-console-standalone/1.9.2/junit-platform-console-standalone-1.9.2.jar ... done
Downloading finished successfully.
```

> **NOTE**: this is very different from auto-dependency resolving in other build
> tools, the resolution and downloading will only happen when you execute the
> command. It's a convenience method to get all the jars you want where they
> should be.

With everything downloaded to the right location, you can now compile and
run your test with JUnit 5:

```shell
./bld compile test
```
```
Compilation finished successfully.
Test plan execution started. Number of static tests: 1
╷
├─ JUnit Jupiter
│  ├─ MyappTest
│  │  ├─ verifyHello()
│  │  │       tags: []
│  │  │   uniqueId: [engine:junit-jupiter]/[class:com.example.MyappTest]/[method:verifyHello()]
│  │  │     parent: [engine:junit-jupiter]/[class:com.example.MyappTest]
│  │  │     source: MethodSource [className = 'com.example.MyappTest', methodName = 'verifyHello', methodParameterTypes = '']
│  │  │   duration: 11 ms
│  │  │     status: ✔ SUCCESSFUL
│  └─ MyappTest finished after 15 ms.
└─ JUnit Jupiter finished after 23 ms.
Test plan execution finished. Number of all tests: 1

Test run finished after 39 ms
[         2 containers found      ]
[         0 containers skipped    ]
[         2 containers started    ]
[         0 containers aborted    ]
[         2 containers successful ]
[         0 containers failed     ]
[         1 tests found           ]
[         0 tests skipped         ]
[         1 tests started         ]
[         0 tests aborted         ]
[         1 tests successful      ]
[         0 tests failed          ]
```

Beautiful!

---

*Next learn more about [Project Options](Bld-Project-Options)*