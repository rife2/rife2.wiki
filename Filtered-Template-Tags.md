RIFE2 supports a collection of specifically named template value and block tags
that can be used to integrate with various features of the framework, called
filtered tags. These tags will be detected when a template is parsed and 
they will be compiled into the template's byte code, having a negligible runtime
performance impact.

The filtered value tags will only be set when you have not provided a value for
them yourself, still offering full templating flexibility.

## Web Engine Filtered Tags

These are the filtered value tags that are supported by the RIFE2 web engine:

```html
<!--v webapp:rootUrl/-->        // the root URL of your web app deployment
<!--v server:rootUrl/-->        // the root URL of your servlet container
<!--v context:pathInfo/-->      // the path info of the request
<!--v context:paramRandom/-->   // a random query parameter for the deployment
<!--v cookie:[name]/-->         // value of request cookie [name]
<!--v param:[name]/-->          // value of parameter [name]
<!--v route:[field path]/-->    // URL towards route stored in a router field
<!--v render:[classname]/-->    // the full class name of a ValueRenderer
```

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
When the `[field path]` is empty, it will generate the route towards the
currently active route. This makes it very convenient to for instance specify
HTML form `action` URLs.

The `[field path]` will look up the router of your active route and traverse the
public fields to look for a route that matches. This allows you to even go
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

Any combinations of `.` and `^` is supported to navigate through publicly
available router and route field.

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

## Localization Filtered Tags

These are the RIFE2 filtered tags for localization:

```html
<!--v l10n:[key]/-->                // dynamic localization based of resource bundles
<!--v lang:[key]/-->                // fixed localization based on language setting
<!--b lang:[key]:[lang]--><!--/b--> // localization content for specific language
```

## Authentication Filtered Tags

RIFE2 has comprehensive authentication features. When those are used, templates
can automatically display content based on who is logged in and which roles
they have.

These are the RIFE2 filtered tags for authentication:

```html
<!--v auth:[id]/-->                       // display an auth block with the [id] when appropriate
<!--b auth:[id]--><!--/b-->               // display block for auth:[id] when authenticated
<!--b auth:[id]::login:[user]--><!--/b--> // display block for auth:[id] when login is authenticated
<!--b auth:[id]::role:[role]--><!--/b-->  // display block for auth:[id] when role is authenticated
```

---

*Next learn more about [Template Types](Template-Types)*