RIFE2's `bld` files are pure Java sources, you can edit them with any Java IDE
and the RIFE2 jar and javadocs will provide all the assistance you may require.

## Commands

Your project's build files declares which commands are available to the build
system. The standard `Project` and `WebProject` already declare the commands
you've seen in the [previous overview](Standard-Commands-Bld).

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

**WIP**

---

*Next learn more about [RIFE2 Requirements](Requirements)*