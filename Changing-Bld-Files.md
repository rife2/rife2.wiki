RIFE2's `bld` files are pure Java sources, you can edit them with any Java IDE
and the RIFE2's jar and javadocs will provide all the assistance you may require.

## Commands

Your project's build file declares which commands are available to the build
system. The standard `Project` and `WebProject` already declare the commands
you've seen in the [previous overview](Standard-Bld-Commands).

The easiest way to create a new command, or to override an existing one, is to
create a method in your build file and to annotate it with `@BuildCommand`.

For example:

```java
public class MyappBuild extends WebProject {
    public MyappBuild() {
        // ...
    }

    @BuildCommand
    public void newcommand() {
        System.out.println("This is my new command");
    }

    @Override
    public void test()
    throws Exception {
        System.out.println("Do something before testing");
        super.test();
    }

    // public static void main ...
}
```

You can your new command:

```shell
./bld newcommand
This is my new command
```

Or the modified test one:

```shell
./bld test
Do something before testing
╷
└─ JUnit Jupiter ✔

Test run finished after 23 ms
[         1 containers found      ]
[         0 containers skipped    ]
[         1 containers started    ]
[         0 containers aborted    ]
[         1 containers successful ]
[         0 containers failed     ]
[         0 tests found           ]
[         0 tests skipped         ]
[         0 tests started         ]
[         0 tests aborted         ]
[         0 tests successful      ]
[         0 tests failed          ]

```

## Command lambdas and classes

Another way to register new commands is to provide the logic for them in your
constructor, for example:

```java
public class MyappBuild extends WebProject {
    public MyappBuild() {
        // ...
        buildCommands().put("newcommand", () -> {
            System.out.println("This is my new command");
        });
    }
    // ...
}
```

Alternatively, you can also create a class that implements
`CommandDefinition` if you want to further modularize your code:

```java
public class MyappBuild extends WebProject {
    public static class NewCommand implements CommandDefinition {
        public void execute()  {
            System.out.println("This is my new command");
        }
    }
    
    public MyappBuild() {
        // ...
        buildCommands().put("newcommand", new NewCommand());
    }
    // ...
}
```

## Operations

As you can see above, commands are just regular Java methods and can really do
anything you want. `bld` implements a series of operations that are called by
most of the standard commands. For example. these are directly from the source
code of the `Project` class:

```java
    // ...

    @BuildCommand(help = RunHelp.class)
    public void run()
    throws Exception {
        new RunOperation().fromProject(this).execute();
    }

    @BuildCommand(help = TestHelp.class)
    public void test()
    throws Exception {
        new TestOperation().fromProject(this).execute();
    }
    
    // ...
```

The [javadocs](https://rife2.github.io/rife2/rife/bld/operations/package-summary.html)
of the standard operations provide all the details of their features.
Instead of delegating to the parent `test()` method in the first example, you
could customize the `TestOperation` with other options that might be more
appropriate:


```java
public class MyappBuild extends WebProject {
    // ...

    @Override
    public void test()
    throws Exception {
        System.out.println("Do something before testing");
        new TestOperation()
            .fromProject(this)
            .mainClass("your.test.ToolExecutor")
            .execute();
    }

    // public static void main ...
}
```

## Command help

The `BuildCommand` annotation can optionally take a `help` argument. This is an
implementation of the `CommandHelp` interface that will be used when displaying
help with `bld`'s `help` command.

For example:

```java
public class TestHelp implements CommandHelp {
    public String getSummary() {
        return "Tests the project";
    }

    public String getDescription(String topic) {
        return StringUtils.replace("""
            Tests the project.
                        
            Usage : ${topic}""", "${topic}", topic);
    }
}
```

---

*Next learn more about [Configuring Bld Files](Configuring-Bld-Files)*