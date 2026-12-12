RIFE2's template engine can be used in any Java application or web framework.

## Example

As an example, let's dynamically change the content of an HTML template and
print it to the standard out, without the web engine being in sight.

```java
public class App {
    public static void main(String[] args) {
        var t = TemplateFactory.HTML.get("hello");
        t.setBlock("content", "greeting");
        System.out.println(t.getContent());
    }
}
```

With the `hello.html` file being in the class path:

```html
<!DOCTYPE html>
<html lang="en">
<body>
<!--v content--><!--/v-->
<!--b greeting-->Hello World<!--/b-->
</body>
</html>
```

As you can probably guess, the output to the console will be:

```
<!DOCTYPE html>
<html lang="en">
<body>
Hello World

</body>
</html>
```

## Configuration

All that's needed for this to work is to include the RIFE2 jar on the
classpath.

In [bld](https://rife2.com/bld):

If the project was created by bld, the dependency is already included, otherwise:

```java
scope(compile)
    .include(dependency("com.uwyn.rife2", "rife2", "1.10.1"));
```

In Gradle:
```kotlin
implementation("com.uwyn.rife2:rife2:1.10.1")
```

In Maven:
```xml
<dependency>
  <groupId>com.uwyn.rife2</groupId>
  <artifactId>rife2</artifactId>
  <version>1.10.1</version>
</dependency>
```

## Pre-compile Templates

When you package your application, you'll probably want to include the template
`.class` files instead of the source files.

This can be easily done by excluding the template files from your jar package
creation and using the RIFE2's `TemplateDeployer` class to generate all the
template classes.

### [Bld](https://rife2.com/bld)

If you're using `bld`, the standard `precompile` command does all the heavy lifting
to generate the template classes into your target build directory:

```console
./bld precompile
```

### Gradle

If you're using the RIFE2 Gradle plugin, you can enable template pre-compilation
by indicating which template types you want this to happen for. You can edit
`app/build.gradle.kts` as such:

```kotlin
import com.uwyn.rife2.gradle.TemplateType.*
//...
rife2 {
    version.set("1.10.1")
    uberMainClass.set("hello.AppSiteUber")
    useAgent.set(true)
    precompiledTemplateTypes.add(HTML)
}
//...
```

If you're using RIFE2 standalone without a web application, this is how you
could set up template deployment in a Gradle task:

```kotlin

sourceSets.main {
    resources.exclude("*.html")
}

tasks.register<JavaExec>("precompileTemplates") {
    classpath = sourceSets["main"].runtimeClasspath
    mainClass.set("rife.template.TemplateDeployer")
    args = listOf("-verbose",
        "-t", "html",
        "-d", "${projectDir}/build/classes/java/main",
        "-encoding", "UTF-8", "${projectDir}/src/main/resources")
}

tasks.jar {
    dependsOn("precompileTemplates")
}
```

---

*Next learn more about [Datasources](Datasources)*