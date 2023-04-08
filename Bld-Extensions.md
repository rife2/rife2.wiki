`bld` project files are [written in Java](What-Is-Bld) and are automatically
compiled before executing the commands. Like any Java application, your project
file can only use classes that are present on the classpath. The standard Java
JDK and RIFE2 are always available to `bld` and are already very powerful, but
you often need custom features in order to perform more specialized build tasks.

This is where `bld` extensions come into play.

## What are `bld` extensions?

There is no plugin API nor plugin architecture for `bld`. Extensions are merely
classes that will be available to your build sources, so that you can write
build code that depends on other libraries. Just like the other classpath
entries that are used to compile your main application, the classpath of your
build sources is automatically created from the jar files that are present in
the `lib/bld` directory of your project.

You could manually place libraries in that directory, but it might be
inconvenient to track down and download all required dependencies.

## The `bld-wrapper.properties` file

The requirement to compile your build file, presents a chicken-and-egg situation
if you would also specify the extension dependencies there. Therefore, you
instead add properties the `lib/bld/bld-wrapper.properties` to indicate
extension dependencies and repositories.

For example:

```properties
bld.downloadExtensionSources=true
bld.downloadExtensionJavadoc=false
bld.extensions=com.uwyn.rife2:bld-antlr4:1.0.0
bld.repositories=MAVEN_CENTRAL,RIFE2_RELEASES
rife2.downloadLocation=
rife2.version=1.5.18
```

Let's go over the properties:

### Versioning

The `rife2.version` is critical, it tells `bld` which version of RIFE2 to
use. That version will be automatically downloaded from Maven central but by
specifying a `rife2.downloadLocation` you can provide a path where the jar file
will be downloaded from instead. You should never have to change this, it's
mainly used to test pre-release artifacts amongst all the RIFE2 projects.

### Extension dependencies

Any property starting with `bld.extension`, can contain a comma-seperated list
of extensions in the common dependency description format
`groupId:arfifactId:version`.

### Extension repositories

The property `bld.repositories` contains a comma separated list of Maven
repositories. You have three ways to specify a repository:

* Use one of standard repositories are available as shortcuts:
`APACHE`, `MAVEN_CENTRAL`, `MAVEN_LOCAL`, `RIFE2_RELEASES`, `RIFE2_SNAPSHOT`,
`SONATYPE_RELEASES`, and `SONATYPE_SNAPSHOTS`.
* Type in the complete location, for instance: `https://repo1.maven.org/maven2/`
* Use a repository name that will be resolved through the
  [hierarchical properties](Bld-Sensitive-and-Common-Data.md)

To resolve a repository name through the properties, `bld` looks for three
property name patterns. For instance, consider the repository name `rife2` will
work with the following properties:

```properties
bld.repo.rife2=https://repo.rife2.com/releases
bld.repo.rife2.username=youruser
bld.repo.rife2.password=yourpass
```

### Extension artifacts

The final two properties `bld.downloadExtensionSources` and
`bld.downloadExtensionJavadoc` respectively also download the sources and the
javadoc artifacts of the specified dependencies.

## Finding extensions

A growing collection of `bld` extensions are available through the RIFE2 Maven
repository at https://repo.rife2.com. These are specifically designed to
provide `bld` operations that work in a similar way as the standard `bld`
operations. Please refer to the extension documentation for usage instructions.

Don't forget that extensions are simply Java classes! You can specify any Maven
dependency as an extension and use it to implement your own custom build
commands or operations.

---

*Next learn more about [RIFE2 Requirements](Requirements)*