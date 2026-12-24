RIFE2 supports a collection of specifically named template value and block tags
that can be used to integrate with various features of the framework, called
filtered tags. These tags will be detected when a template is parsed and 
they will be compiled into the template's byte code, having a negligible runtime
performance impact.

The filtered value tags will only be set when you have not provided a value for
them yourself, still offering full templating flexibility.

## Web engine filtered tags

These are the filtered value tags that are supported by the RIFE2 web engine:

```html
<!--v webapp:rootUrl/-->            // the root URL of your web app deployment
<!--v server:rootUrl/-->            // the root URL of your servlet container
<!--v config:[name]/-->             // value of config parameter [name]
<!--v context:pathInfo/-->          // the path info of the request
<!--v context:paramRandom/-->       // a random query parameter for the deployment
<!--v context:paramContId/-->       // query parameter with active continuation ID
<!--v context:contId/-->            // value of active continuation ID
<!--v context:csrfToken/-->         // the CSRF token of this browser
<!--v context:htmxHeaders/-->       // hx-headers attribute with the active CSRF token
<!--v context:nativeAppScript/-->   // the script that the pages need inside an app
<!--v context:reloadScript/-->      // the script that reloads the page under the reloader
<!--v cookie:[name]/-->             // value of request cookie [name]
<!--v param:[name]/-->              // value of parameter [name]
<!--v property:[name]/-->           // value of hierarchical property [name]
<!--v attribute:[name]/-->          // string value of request attribute [name]
<!--v route:[field path]/-->        // URL towards route stored in a router field
<!--v route:action:[field path]/--> // form action towards route from field
<!--v route:inputs:[field path]/--> // form hidden inputs towards route from field
<!--v render:[classname]/-->        // the full class name of a ValueRenderer
```

When a filtered value has nothing to show, it renders as its tag, like any
template value that hasn't been set. For `config:`, `cookie:`, `param:`,
`property:` and `attribute:` this happens when the named data isn't there, so
a misspelled name or a missing parameter stays visible instead of silently
disappearing. When the data can legitimately be absent, give the tag default
content, which can be empty:

```html
<input name="q" value="{{v param:q}}{{/v}}">
```

Since 1.10.1, the `context:` values that are only available for some requests
behave differently: `context:contId` and `context:paramContId` without an
active continuation, and `context:htmxHeaders` without an active CSRF token,
render blank unless you give them default content. As of RIFE2 v1.11,
`context:reloadScript` does the same when the application doesn't run under
the [reloader](Hot-Reload).

### The tag `context:nativeAppScript`

As of RIFE2 v1.11, a site that runs inside an iOS, macOS, visionOS, Android or
Linux app includes the script that its pages need there with this tag in their
`<head>`, after the viewport `<meta>`:

```html
<!--v context:nativeAppScript/-->
```

It renders a `<script>` element when the property `rife.nativeapp.platform`
is set, which the app tells the site through `rife.nativeapp.NativeApp`, and
is blank otherwise, like in a browser. Only a [site runner](Site-Runner)
that's told the platform serves the script itself. What the script does is
described in [rife2-native-app](https://github.com/rife2/rife2-native-app#the-pages).

### The tag `context:paramRandom`

Each time your web application is deployed, RIFE2 will generate a random number
for that deployment. This can be useful to force caches to refresh stylesheet
or javascript files for your application.

For example, consider the following style sheet link:

```html
<link rel="stylesheet" href="{{v webapp:rootUrl/}}css/style.css?{{v context:paramRandom/}}">
```

It first uses the `webapp:rootUrl` filtered value to ensure that the link is
always correct, regardless where the deployment is done or which route is
serving the request. Then it uses `context:paramRandom` which will add a query
parameter in the format `rnd=[number]`. Each time your application deploys,
`[number]` will change and your style sheet will reload, even if browsers have
already cached it.

### The tag `route:[field path]`

You've already encountered the `route:` filtered value tag [previously](Bidirectional-Templates).

When the `[field path]` is empty, it will generate the URL towards the
currently active route. This makes it very convenient to for instance specify
HTML form `action` URLs.

The `[field path]` will look up the router of your active route and traverse its
fields to look for a route that matches. This allows you to even go
into router fields that are part of a group.

A field hierarchy can be expressed by separating the name with a dot `.`, just
like a regular Java field hierarchy. In order to be able to refer to any field
in your router hierarchy, even from within groups, the field path supports the
following additional syntax:

```java
routerField               // relative path, starting at current router
.siteField                // absolute path, starting at your main site
.topLevel.group.someField // absolute path, delving into two router groups
^parentField              // relative path, using a field in the parent router
^^grandParentField        // relative path, using a field two levels up
^parentRouter.routerField // relative path, using a field from a router in the parent
```

Any combinations of `.` and `^` is supported to navigate through the
router and route fields.

### The tags `route:action:[field path]` and `route:inputs:[field path]`

Both these tags operate in the same way as the `route:[field path]` tag, but
they're intended to be used with HTML forms by splitting up the `action` part
for the URL path and the hidden `inputs` part for the parameters. You should
always use both these tags together, otherwise RIFE2 might not generate the
transferred state correctly.

### The tag `render:[classname]`

Sometimes you want to display content that is dynamically generated but is
not dependent on the HTTP request, for instance the current date and time.

This can be achieved by implementing a `ValueRenderer`.

For example, consider this value renderer:

```java
package hello;

import rife.config.RifeConfig;
import rife.template.*;
import java.util.Date;

public class DateRenderer implements ValueRenderer {
    public String render(Template template, String valueId, String differentiator) {
        return RifeConfig.tools().getDefaultShortDateFormat().format(new Date());
    }
}
```

Will then always display the current date when used in a template:

```html
<!DOCTYPE html>
<html lang="en">
<body>
<!--v render:hello.DateRenderer/--><br>
</body>
</html>
```

Since you might want to use multiple instances of a value renderer, you can also
provide a differentiator suffix. This will be provided to the `ValueRenderer`'s
`render` method in order to allow each instance of the renderer to be
differentiated.

```html
<!--v render:hello.DateRenderer:first/--><br>
<!--v render:hello.DateRenderer:second/--><br>
```

## Localization filtered tags

These are the RIFE2 filtered tags for localization:

```html
<!--v l10n:[key]/-->                // dynamic localization based of resource bundles
<!--v lang:[key]/-->                // fixed localization based on language setting
<!--b lang:[key]:[lang]--><!--/b--> // localization content for specific language
```

### The tag `l10n:[key]`

Java provides a standard way for localizing content through the use of resource
bundles. They basically provide a list of key/value mappings where the value
changes for the `Locale` that is used.

RIFE2 provides several ways of registering `ResourceBundle` instances, for instance:

* Adding them to individual template instances through  
`template.addResourceBundle()`
* Adding them to the global `RifeConfig` for all templates of a particular type:  
`RifeConfig.template().setDefaultResourceBundles()`

From then on, any `[key]` that can be found the registered resource bundles will
have its `l10n:[key]` value tag replaced in the template.

The `l10n` has an additional format where you can provide the resource bundle
directly in the template through `l10n:[bundle path]:[key]`. The `ResourceBundle`
will be looked up through the `[bundle path]` and instantiated using a `Locale`
that uses the default RIFE language obtained from
`RifeConfig.tools().getDefaultLanguage()`.

In both forms, a key that isn't in the bundles leaves the value alone, so the
tag's default content shows, or the tag itself when it has none. A
`[bundle path]` that can't be found throws a `ResourceBundleNotFoundException`.

> **NOTE:** a missing key leaves the value alone in the form with a
> `[bundle path]` as of RIFE2 v1.11.

> **NOTE:** localized values are encoded defensively. Markup and entities like
> `<b>` or `&amp;` in a resource bundle are kept as they are, so that
> translations can contain HTML, and in HTML templates only the characters
> that have a named HTML entity, like `é` or `€`, are turned into entities. This means that resource bundle
> values are trusted content. Text that users provide should be set with
> `setValueEncoded` instead.

### The tag `lang:[key]`

Sometimes you want to put localized content directly into your templates and
have it be displayed depending on which language is active. This can be achieved
with the `lang:[key]` tags.

The value tag provides the location where the localized content needs to be
displayed and the block tag provided the content for an individual language.
RIFE2 will automatically assign the block to the value by using the language
that was set in the template instance through the `template.setLanguage()`
method. If no language is set, `RifeConfig.tools().getDefaultLanguage()` is
used.

## Authentication filtered tags

RIFE2 has comprehensive authentication features. When those are used, templates
can automatically display content based on who is logged in and which roles
they have.

These are the RIFE2 filtered tags for authentication:

```html
<!--v auth:[id]/-->                       // display an auth block with the [id] when appropriate
<!--b auth:[id]--><!--/b-->               // display block for auth:[id] when authenticated
<!--b auth:[id]::login:[user]--><!--/b--> // display block for auth:[id] when [user] is authenticated
<!--b auth:[id]::role:[role]--><!--/b-->  // display block for auth:[id] when [role] is authenticated
```

### The tag `auth:[id]`

The value tag `auth:[id]` provides a location in which authenticated content
will be displayed. That location is identified through the `[id]`.

The corresponding block tags will then provide content to display depending on
various conditions:

These are the block tags that can be used:

* Block tag `auth:[id]`  
This block is displayed when any user is authenticated
* Block tag `auth:[id]::login:[user]`  
This block is displayed when a user is authenticated with login `[user]`
* Block tag `auth:[id]::role:[role]`  
This block is displayed when a user is authenticated that has the role `[role]`

---

*Next learn about [Value Renderers](Value-Renderers)*