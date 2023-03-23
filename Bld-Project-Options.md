Your IDE or the [`Project` Javadoc](https://rife2.github.io/rife2/rife/bld/Project.html)
will give you an overview of all the project options that are available to you.

Before you start customizing everything, it's worth going over a few design
decisions.

As you saw before, your build file extend the `Project` class, meaning that
it's the only entity that has access to the `Project` fields, which are
`protected`.

```java
public class MyappBuild extends Project {
    public MyappBuild() {
        pkg = "com.example";                  // the root Java package of your project
        name = "Myapp";                       // the name of your project
        mainClass = "com.example.MyappMain";  // the fully qualified main class of your project
        version = version(0,1,0);             // your project's version
    }
    // public static void main ...
}
```

This makes it very convenient and intuitive to simply assign values to the
project options. Below is the current list of available `Project` fields for
configuration:

```java
// required
File workDirectory;     // The work directory of the project.
String pkg;             // The project's package.
String name;            // The project's name.
VersionNumber version;  // The project's version.
String mainClass;       // The project's main class.

// optional
List repositories;              // The project's repositories for dependency resolution.
DependencyScopes dependencies;  // The project's dependencies.

List precompiledTemplateTypes;  // The project's precompiled template types.
Integer javaRelease;            // The project's Java release version for compilation.
List compileJavacOptions;       // The project's javac options for compilation.
String javaTool;                // The tool that is used for running the java main class.
List runJavaOptions;            // The project's java options for the run command.
List testJavaOptions;           // The project's java options for the test command.
String testToolMainClass;       // The project's test tool main class.
List testToolOptions;           // The project's test tool options.
String archiveBaseName;         // The base name that is used for creating archives.
String jarFileName;             // The filename to use for the main jar archive creation.
String uberJarFileName;         // The filename to use for the uber jar archive creation.
String uberJarMainClass;        // The main class to run the UberJar with.

File srcDirectory;                       // The source code directory.
File srcBldDirectory;                    // The bld source code directory.
File srcBldJavaDirectory;                // The bld java source code directory.
File srcMainDirectory;                   // The main source code directory.
File srcMainJavaDirectory;               // The main java source code directory.
File srcMainResourcesDirectory;          // The main resources source code directory.
File srcMainResourcesTemplatesDirectory; // The main template resources source code directory.
File srcTestDirectory;                   // The test source code directory.
File srcTestJavaDirectory;               // The test java source code directory.
File libDirectory;                       // The lib directory.
File libCompileDirectory;                // The compile scope lib directory.
File libRuntimeDirectory;                // The runtime scope lib directory.
File libStandaloneDirectory;             // The standalone scope lib directory.
File libTestDirectory;                   // The test scope lib directory.
File buildDirectory;                     // The build directory.
File buildBldDirectory;                  // The bld build directory.
File buildDistDirectory;                 // The dist build directory.
File buildMainDirectory;                 // The main build directory.
File buildTemplatesDirectory;            // The templates build directory.
File buildTestDirectory;                 // The test build directory.
```

Now, if you look at the [`Project` Javadoc](https://rife2.github.io/rife2/rife/bld/Project.html)
again and scroll down to the methods, you'll see that for each option field
there's identically named method. Anything from outside your project class will
be using those methods to access these options, and if any of the optional ones
aren't filled in, `bld` will provide a meaningful default value.

The option methods for the directories are also using a smart hierarchical
default behavior. For instance, if you set `srcDirectory()` to a particular
path, then any of the sub-directories `srcBldDirector()`, `srcMainDirectory()`, ...
will automatically adapt unless you provide a different option for those too.

---

** WIP **

---

*Next learn more about [RIFE2 Requirements](Requirements)*