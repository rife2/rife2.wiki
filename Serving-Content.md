The CMF provides `ServeContent`, an element implementation that streams content
data directly to a browser according to the path info that the element receives. 
This path info will be used as the content path when it is retrieved from the
`ContentManager`. 

You can for example integrate this element in your site structure like this:
```java
Route serve = get("/serve", PathInfoHandling.CAPTURE, new ServeContent(datasource));
```

You can now access the content directly with your browser, for instance through:  
`https://localhost:8080/serve/newsitem/65/imageSmall`

Each response carries an `ETag` and a `Last-Modified` date, so that a browser
that revalidates its copy gets a `304 Not Modified` for as long as the content
hasn't changed. Storing new content for the path changes its `ETag`. Content
types that RIFE2 compresses with gzip get a weak `ETag`, since compression
changes the bytes that are sent.

Raw content that isn't compressed, like audio and video, can also be requested
in parts through the `Range` header, which players use to seek and which Safari
and iOS web views require before they play media. An `If-Range` header with
the content's `ETag` or `Last-Modified` date makes sure that the part comes
from the version that the browser already has.

> **NOTE:** the `ETag`, `If-None-Match` and `Range` support is available as of
> RIFE2 v1.11.

Very often, you however also want to integrate this into an HTML page and
display the content there. The `ContentQueryManager` provides the
`getContentForHtml()` method that allows you to handle that for you.

For instance, to display the property `imageSmall` of a `newsItem` bean in a
template, you could write this:

```java
t.setValue("imageSmall", manager.getContentForHtml(newsItem, "imageSmall", c, serve));
```

RIFE2 will automatically generate HTML that could look like this, using any
available content properties to make this HTML as well-formatted as possible
(like the width and height in the example below):

```html
<img src="http://localhost:8080/serve/newsitem/65/imagesmall" width="100" height="84" alt="" />
```

Where `c` is your `Context`, and `serve` is an instance of the route towards
the `ServeContent` element you set up.

> **NOTE:** images are considered to be hidpi by default, so the `width` and
> `height` of the generated tag are half of the stored image's size in
> pixels, which keeps them sharp on high density screens. The tag above
> could come from an image that was restricted to a width of 200. Set the
> `hidpi` content attribute to `false` to use the stored size instead:
> `.contentAttribute("hidpi", false)`.

---

*Next learn more about [CMF Example](CMF-Example)*