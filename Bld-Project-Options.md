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
File workDirectory;
String pkg;
String name;
VersionNumber version;
String mainClass;

// optional
List<Repository> repositories;
DependencyScopes dependencies;

List<TemplateType> precompiledTemplateTypes;
List<String> compileJavacOptions;
String javaTool;
List<String> runJavaOptions;
List<String> testJavaOptions;
String testToolMainClass;
List<String> testToolOptions;
String archiveBaseName;
String jarFileName;
String uberJarFileName;
String uberJarMainClass;

File srcDirectory;
File srcBldDirectory;
File srcBldJavaDirectory;
File srcMainDirectory;
File srcMainJavaDirectory;
File srcMainResourcesDirectory;
File srcMainResourcesTemplatesDirectory;
File srcTestJDirectory;
File srcTestJavaDirectory;
File libDirectory;
File libCompileDirectory;
File libRuntimeDirectory;
File libStandaloneDirectory;
File libTestDirectory;
File buildDirectory;
File buildBldDirectory;
File buildDistDirectory;
File buildMainDirectory;
File buildTemplatesDirectory;
File buildTestDirectory;
```

Now, if you look at the [`Project` Javadoc](https://rife2.github.io/rife2/rife/bld/Project.html)
again and scroll down to the methods, you'll see that for each of the option
fields there's identically named methods. Anything from outside your project
class will be using those methods to access these options, and if any of the
optional ones aren't filled in, `bld` will provide a meaningful default value.

The option methods for the directories are also using a smart hierarchical
default behavior. For instance, if you set `srcDirectory` to a particular
path, then any of the sub-directories `srcBldDirectory`, `srcMainDirectory`, ...
will automatically adapt unless you provide a different option for those too.

---

** WIP **

---

*Next learn more about [RIFE2 Requirements](Requirements)*