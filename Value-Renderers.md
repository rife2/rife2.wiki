We already briefly covered template value renderers in the previous section
about [filtered template tags](Filtered-Template-Tags.md).

As a reminder, value renderers operate autonomously and can be very useful when
creating reusable modules that are shared across your templates. All that's
needed, is implementing the following interface:

```java
public interface ValueRenderer {
    String render(Template template, String valueId, String differentiator);
}
```

> **NOTE**: We have a growing collection of value renderers available as a
> dedicated project. You can find more details about how to use these on the
> [rife2-template-renderers](https://github.com/rife2/rife2-template-renderers)
> GitHub project page. Their sources can also be very informative to learn about
> the capabilities of value renderers.

## Value renderer lifecycle

Value renderers are instantiated and rendered each time the contents of a block
are assembled, either through the `setBlock`, `appendBlock`, `getBlock` or
`getContent` methods. It's important to realize that RIFE2 templates don't have
an execution flow, nor a runtime model, it's only through manipulation from
Java that content gets generated and composed.

If you want to append a block multiple times with a value renderer,
and that value renderer looks up data from the template, make sure that you set
the relevant value or attribute before appending the block.

For instance, consider this value renderer class:

```java
package pkg;
public class LinkShortener implements ValueRenderer {
    public String render(Template template, String valueId, String differentiator) {
        if (differentiator != null && template.hasValueId(differentiator)) {
            return template.getValue(differentiator).substring(0, 13) + "...";
        }
        return "";
    }
}
```

and this template:

```html
<!--v links/-->
<!--b linkBlock--><a href="<!--v link/-->"><!--v render:pkg.LinkShortener:link/--></a><br>
<!--/b-->
```

The following Java code is then most likely what you want to use, note that
`setValueEncoded` is used *before* `appendBlock`.

```java
var t = c.template("links");
var links = List.of("https://www.uwyn.com", "https://rife2.com", "https://github.com/rife2/rife2");
for (var link : links) {
    t.setValueEncoded("link", link);
    t.appendBlock("links", "linkBlock");
}
```

The resulting HTML will be:

```html
<a href="https://www.uwyn.com">https://www.u...</a><br>
<a href="https://rife2.com">https://rife2...</a><br>
<a href="https://github.com/rife2/rife2">https://githu...</a><br>
```

## Value renderer internals

Let's take a closer look at what is going on inside a value renderer with an
example.

For instance, the `rife.render.QrCode` value renderer from
[rife2-template-renderers](https://github.com/rife2/rife2-template-renderers).

To use it in your template, create an appropriate filtered value tag:

```html
<!--v render:rife.render.QrCode:codedData/-->
```

The arguments of the `render` method will then be the following:

* valueId : `render:rife.render.QrCode:codedData`
* differentiator : `codedData`

Since you also receive an instance of the template that the value is being
rendered into, you can use the differentiator to look up the data of an
attribute or another value:

```java
public String render(Template t, String valueId, String differentiator) {
    var size = "150x150";
    var data = t.getValueOrAttribute(differentiator);
    // do something with the data
    return RenderUtils.makeQrCode(data, size);
}
```

Additionally, each template value tag has the ability to contain default
content. Normally you'd use that to display default content when the value
hasn't been set, but in this can you can also use it to provide richer data
to the value renderer with the `getDefaultValue` method.

For example:

```java
public String render(Template t, String valueId, String differentiator) {
    var size = "150x150";
    var default_value = t.getDefaultValue(valueId);
    // do something with the default_value
    return RenderUtils.makeQrCode(t.getValueOrAttribute(differentiator), size);
}
```

The `QrCode` renderer takes an interesting approach in that it interprets the
default value as a standard Java properties to provide additional configuration.

```java
public String render(Template t, String valueId, String differentiator) {
    var size = "150x150";
    var default_value = t.getDefaultValue(valueId);
    if (default_value != null) {
        var properties = new Properties();
        try {
            properties.load(new StringReader(default_value));
            size = properties.getProperty("size", size);
        } catch (IOException ignore) {
            // do nothing
        }
    }
    return RenderUtils.makeQrCode(t.getValueOrAttribute(differentiator), size);
}
```

Now, you can use the value renderer in your template and provide the actual size
you want the QR code to render with. Of course, make sure to first set the
`codedData` template value or attribute to the data that you want to embed into
the generated QR code.

```html
<!--v render:rife.render.QrCode:codedData-->
size=200x200
<!--/v-->
```

## Context template attribute

Whenever you obtain your template from the web engine content with
`c.template(name)`, RIFE2 automatically registers a template attribute with the
name `Context.class.getName()`. This further opens up the value renderer
capabilities because it's able to interact with everything that is available
through the web engine.

---

*Next learn more about [Template Types](Template-Types)*