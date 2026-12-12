Configuration provides a way to pass parameters and lists to your application,
and to be able to change and save them without having to use a database.

## Config schema

Configuration is done through XML files with the following tags:

* `<param name="param.name">value</param>`  
  sets a parameter to the provided value, optionally taking a `final` attribute
* `<list name="list.name"></list>`  
  creates a named list with `item` tags, optionally taking a `final` attribute
* `<item>value</item>`  
  adds an item to the list it's declared in
* `<property name="prop.name"/>`  
  will be replaced with the property value from the hierarchical properties
* `<value name="param.name"/>`  
  will be replaced with the previously declared parameter value of that name
* `<selector class="package.name"/>`  
  will be replaced with result of the provided NameSelector class
* `<include>config/name.xml</include>`  
  includes another configuration that's looked up through the same resource finder

Parameters and lists can be specified multiple times with the same name,
replacing their previous values, this can be especially useful when including
other config files.

Both the `param` and the `list` tags support a `final` attribute that prevents
any further modification of those configuration settings. This can be used to
force a value even though other means could try to change it.

Here's a complete example of a config XML file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE config SYSTEM "/dtd/config.dtd">
<config>
    <list name="list1">
        <item>item1</item>
        <item>item2:<property name="prop.name"/></item>
    </list>
    <list name="list2" final="true">
        <item>item3</item>
        <item>item4</item>
    </list>
    <param name="param1">5133</param>
    <param name="param2">astring<value name="param1"/></param>
    <param name="param3" final="true">value</param>
    <include>xml/config-<selector class="NameSelectorHostname"/>.xml</include>
</config>
```

## Flexible inclusion

Configuration XML files are capable of including others with the `include` tag,
this imports all the parameters and lists from the included configuration file
into the including file. Also, all the parameters and lists from the including
file will be available as the base for the included file.

This allows you to for example use a common configuration for database table
names with prefixes in the included file and provide a different prefix in each
including file.

For example consider these files:

`config-host1.xml`:
```xml
<config>
    <param name="prefix">tst</param>
    <include>config-common.xml</include>
</config>
```

`config-host2.xml`:
```xml
<config>
    <param name="prefix">v10</param>
    <include>config-common.xml</include>
</config>
```

`config-common.xml`:
```xml
<config>
  <param name="table.agent"><value name="prefix"/>Agent</param>
  <param name="table.offers"><value name="prefix"/>Offers</param>
</config>
```

Which will result in the following configuration settings:

on `host1`:
```
table.agent  = tstAgent
table.offers = tstOffers
```

on `host2`:
```
table.agent  = v10Agent
table.offers = v10Offers
```

## Name selectors

When creating an application, it is often necessary to have a different set
of configuration values during development than during deployment. Different
development machines or continuous integration systems might also require 
other configurations.

`NameSelector` classes provide a way for names to be dynamically selected at
runtime, for instance based on hostname, username, operating system, or any
custom heuristic. The `selector` tag's `class` attribute can either take a
fully qualified class name, or a short name that will be looked for in the 
`rife.selector` package.

RIFE2 comes with the following name selectors:

* `NameSelectorHostname` : returns the current hostname
* `NameSelectorOs` : returns the current operating system
* `NameSelectorProperty` : returns the value of the `rife.application` property
* `NameSelectorUser` : returns the current user

When name selectors are combined with flexible inclusion, it's possible to
dynamically change which files are loaded for many different scenarios.

> **NOTE:** when used in the `include` tag, the value of name selectors will
> be lower-cased and the space (` `) and dot (`.`) characters will be replaced
> with an underscore (`_`).

For example:

```xml
<include>config-<selector class="NameSelectorOs"/>.xml</include>
```

Will look for `config-mac_os_x.xml` on a macOS machine and for
`config-linux.xml` on a Linux machine.

## Loading configuration

Configuration can be loaded directly from files, or from resources through
the static methods `Config.fromXmlFile(File)` and
`Config.fromXmlResource(String, HierarchicalProperties)`. The
`HierarchicalProperties` argument is used to resolve the `<property>` tags
against, it's optional for files. If no properties are provided,
`HierarchicalProperties.createSystemInstance()` will be used. Resources can
also be looked up through a `ResourceFinder` with
`Config.fromXmlResource(String, ResourceFinder)`, which also has a variant
that takes the properties.

## Configuration API

Once configuration is loading, you can retrieve and change values and lists
through the appropriate methods.

Here are some of the available methods, please refer to the
[Config javadocs](https://rife2.github.io/rife2/rife/config/Config.html)
for a complete list:

```java
getString(String parameter)                      // Retrieves the string value of a parameter
getString(String parameter, String defaultValue) // Retrieves the string value of a parameter
getStringItems(String list)                      // Retrieves a list as string items
getInt(String parameter)                         // Retrieves the int value of a parameter
getInt(String parameter, int defaultValue)       // Retrieves the int value of a parameter
getIntItems(String list)                         // Retrieves a list as int items
getSerializable(String parameter)                // Retrieves a serialized parameter
getSerializableItems(String list)                // Retrieves a list as serializable items
hasList(String list)                             // Returns whether a list exists
hasParameter(String parameter)                   // Returns whether a parameter exists
        
put(String parameter, int value)                 // Sets the int value of a parameter
put(String parameter, String value)              // Sets the string value of a parameter
put(String parameter, Serializable value)        // Sets the serializable value of a parameter
putItem(String list, String item)                // Adds a new string item to a list
putItem(String list, int item)                   // Adds a new int item to a list
putItem(String list, Serializable item)          // Adds a new serializable item to a list
remove(String parameter)                         // Removes a parameter
removeList(String list)                          // Removes a list
        
storeToPreferences()                             // Store this config to Preferences
storeToXml()                                     // Store this config to its XML file
preferencesNode(Preferences node)                // Changes this config's Preferences node
xmlFile(File file)                               // Changes this config's associated XML file
```

## Storing configuration

RIFE2 will remember which file the configuration was loaded from. If that
file is writable, you can save any changes you made to your configuration using
`config.storeToXml()`. It's also possible to store the configuration to a
different XML file by providing a different `File` argument to `storeToXml`.

> **NOTE:** saving configuration will flatten any of the dynamic features
> of the XML schema that are explained at the beginning of this document.
> The `Config` object itself only has a concept of parameters and lists,
> without knowing if properties, other parameters or name selectors were
> used.

It's quite common to include web application configuration inside a jar file as
a resource. In order to still allow changes to be stored in these situations,
RIFE2 supports two special configuration parameters: `config.preferences.user`
and `config.preferences.system` that allow configuration to be stored to
JDK [Preferences](https://docs.oracle.com/en/java/javase/17/docs/api/java.prefs/java/util/prefs/Preferences.html).

When RIFE2 loads the configuration, it will look for the provided `Preferences`
path, and retrieve parameters and lists from there before retrieving them
from the XML resource.

Only one of these tags is supposed to be provided, if both are present, the
user one will take precedence.

```xml
<param name="config.preferences.user">/preferences/path/to/user/node</param>
```
```xml
<param name="config.preferences.system">/preferences/path/to/system/node</param>
```

When the preferences parameter is set, saving the current state of your config
can be done through `config.storeToPreferences()`.

## Site config

Each [Site](Site) includes a `Config` instance that can be loaded from a
resource or from a file during `setup()` with the `loadConfig(String)` and
`loadConfig(File)` methods. Loading configuration this way conveniently uses
the site's `HierarchicalProperties` and makes a centralized configuration
instance available to the rest of your web application.

The `@Config` [field annotation](Field-Annotations) and `config:parameter`
[filtered template value tag](Filtered-Template-Tags) will use the site's
config instance for their data.

---

*Next learn more about [Scheduler](Scheduler)*
