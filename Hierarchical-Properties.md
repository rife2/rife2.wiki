RIFE2 improves on traditional property structures by creating a hierarchy of
linked property collections. Changes to each collection don't modify others,
but when a specific property is looked up, RIFE2 traverses the hierarchy and
returns the first match. Intelligent caches makes this fast, even with extensive
hierarchies of many property collections.

## Standard hierarchy

From the perspective of an element instance, this is the standard hierarchy
of property collections that will be traversed when RIFE2 is deployed in a
servlet container.

```
    Element Router
           ↓
  [each router group]
           ↓
         Site
           ↓
Filter setupProperties()
 Filter Init Parameters
           ↓
 Java System Properties
           ↓
[Custom Properties File] 
           ↓
  System Env Variables
```

Inside your element, you can then for instance look up a configuration
property, as such:

```java
public void process(Context c) {
    // ...
    c.property("configParameter1");
    // ...
}
```

First this will be looked up through your `Site` and `Router` hierarchy, then
the `web.xml` with `init-param` tags for the RIFE2 filter, the system
properties, an optional custom properties file, and finally your system
environment variables.

You can quickly test things out during development by for instance setting a
system property, but then in production set up the `init-param` with the
appropriate value. As far is your element implementation is concerned, nothing
changes, and it will get the value from the property collection that is the
closest in the hierarchy.

## Empty values

An environment variable or a system property can be set to an empty string,
for instance with `-DconfigParameter1=` or with a variable that a deployment
leaves empty. RIFE2 treats that as a property that isn't configured wherever it
reads a string or checks for a value: `getValueString` returns its default
value, and `hasValue`, `c.hasProperty` and `@Property` fields see the property
as not set.

The property is still in the hierarchy though. `contains` returns `true`, and
`getValue`, `c.property` and the `property:` template tag give back the empty
string as it's stored. An empty value also hides a value with the same name in
a property collection that's farther away, since the lookup stops at the
closest collection that has the name.

> **NOTE:** `hasValue` is available as of RIFE2 v1.11, and `c.hasProperty` and
> `@Property` fields see an empty value as not set as of RIFE2 v1.11.

## Custom properties file

It's common practice to store sensitive data like passwords, private keys, API
keys, ... in a file that can only be accessed by a specific user. When you
provide the `RIFE2_PROPERTIES_FILE` environment variable, RIFE2 will read that
file as a standard Java properties file and insert it into the hierarchy.

This provides a convenient way to isolate certain properties into a dedicated
file and to still be able to use the `HierarchicalProperties` mechanism.

## Property access outside elements

Hierarchical properties are also extremely convenient to configure
application-wide settings, for instance a flag to switch between development
and production mode.

In your site setup, you can for instance check for it:

```java
public class AppSite extends Site {
    public void setup() {
        if (properties().contains("tests-badge.production.deployment")) {
            properties().put("activateLogging", true);
            // production setup, for instance production datasource
        } else {
            properties().put("activateLogging", false);
            // development setup, for instance local development datasource
        }
        // ...
    }

    public static void main(String[] args) {
        new Server().start(new AppSite());
    }
}
```

This can allow you to for instance switch between different setups without
having to maintain separate configuration files, but as you can see it also
allows your `Site` (and any other `Router`), to set their own properties. In
the example above, the site sets a property that indicates whether logging
should be activated or not.

## Properties when not deployed

There are three other main scenarios where there's a property hierarchy,
due to the different layers involved, there are some slight changes.

However, as far as your site, routers and elements are concerned, they all
just transparently work with whatever hierarchy that is provided to them.

### Embedded server

When you're running standalone with the embedded Jetty or Tomcat server:

```
    Element Router
           ↓
  [each router group]
           ↓
         Site
           ↓
Filter setupProperties()
 Server().properties()
           ↓
 Java System Properties
           ↓
[Custom Properties File] 
           ↓
  System Env Variables
```

### Out-of-container tests

When running out-of-container tests, this is the hierarchy:

```
        Element Router
               ↓
      [each router group]
               ↓
             Site
               ↓
MockConversation().properties()
               ↓
     Java System Properties
               ↓
    [Custom Properties File] 
               ↓
      System Env Variables
```

When you create the conversation with its own properties, through
`new MockConversation(site, properties)`, the `Site` will use those properties
as its parent instead, together with any parents that you gave them.

> **NOTE:** this constructor is available as of RIFE2 v1.11.

### Site runner

When running a site in-process with the [Site Runner](Site-Runner), this is
the hierarchy:

```
     Element Router
            ↓
   [each router group]
            ↓
          Site
            ↓
SiteRunner().properties()
            ↓
 Java System Properties
            ↓
[Custom Properties File] 
            ↓
  System Env Variables
```

When you create the runner with its own properties, through
`new SiteRunner(properties)`, the `Site` uses those properties exactly as you
give them, without the system properties as their parent.

> **NOTE:** the site runner is available as of RIFE2 v1.11.

## Property field injection

Class elements allow you to set the `@Property` on any of the fields.

For instance, in case you want to check the `activateLogging` property that
was set in the site above, you could write:

```java
public class YourElement implements Element {
    @Property boolean activateLogging;
    public void process(Context c) {
        if (activateLogging) {
            // activate logging
        }
        
        // ...
    }
}
```

A property that isn't set, or that has an empty value as of RIFE2 v1.11,
leaves the field as it is. A field like `@Property int port = 8080` keeps
`8080` when the site is started with `-Dport=`.

---

*Next learn more about [Dependency Injection](Dependency-Injection)*