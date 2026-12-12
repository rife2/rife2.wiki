Let's put everything in this chapter together and look at a full example.

We're going to build a basic interface to add news items with a title,
text and an image that needs to be converted into a small and medium version.

## Define the NewsItem model

This is what the `NewsItem.java` Java bean could look like:

```java
public class NewsItem extends MetaData {
    private Integer id_;
    private String title_;
    private String text_;
    private byte[] newsImage_;

    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("title")
            .notNull(true)
            .maxLength(90));

         addConstraint(new ConstrainedProperty("text")
            .mimeType(MimeType.APPLICATION_XHTML)   // the CMF will now store this content as XHTML
            .autoRetrieved(true)                    // the CMF will automatically populate the property
            .fragment(true)                         // this is not a full XHTML page
            .notNull(true)
            .notEmpty(true));
        addConstraint(new ConstrainedProperty("newsImage")
            .persistent(false));                    // we're not storing this image, but the other two

        // specify types for content delivery and sizes for automatic rescaling
        addConstraint(new ConstrainedProperty("imageSmall")
            .mimeType(MimeType.IMAGE_JPEG)          // the CMF will now store this content as JPEG
            .contentAttribute("width", 100)         // the image width will be restricted to 100
            .editable(false));                      // the newsImage property should be edited, not this one
        addConstraint(new ConstrainedProperty("imageMedium")
            .mimeType(MimeType.IMAGE_JPEG)          // the CMF will now store this content as JPEG
            .contentAttribute("width", 480)         // the image width will be restricted to 480
            .editable(false));                      // the newsImage property should be edited, not this one
    }

    public void    setId(Integer id)                 { id_ = id; }
    public Integer getId()                           { return id_; }
    public void    setTitle(String title)            { title_ = title; }
    public String  getTitle()                        { return title_; }
    public void    setText(String text)              { text_ = text; }
    public String  getText()                         { return text_; }

    // A setter/getter pair defines a property.
    // In this case, imageSmall and imageMedium are both "virtual"
    // properties, which reference the newsImage property, but
    // are delivered after transformations, i.e. they are resized
    // to the dimensions specified in the Constraints.
    public void   setNewsImage(byte[] newsImage)     { newsImage_ = newsImage; }
    public byte[] getNewsImage()                     { return newsImage_; }
    public void   setImageSmall(byte[] imageSmall)   { }  // dummy setter
    public byte[] getImageSmall()                    { return newsImage_; }
    public void   setImageMedium(byte[] imageMedium) { }  // dummy setter
    public byte[] getImageMedium()                   { return newsImage_; }
}

```
> **NOTE:** The JPEG mimeType on the image properties indicate that the CMF 
> should treat the data as an image that can be converted to JPEG as it is
> stored. Any image format that the active CMF loaders understand, for instance
> PNG or GIF, can be uploaded and RIFE2 will then convert those internally to JPEG.

## Create the `AddNews.java` element

We're using [continuations](Continuations), [form generation](Form-Generation)
and [validation](Validation) to ask the user to fill in the details of a 
`NewsItem`. We continue looping until everything is valid, and then use the
`ContentQueryManager` to save the news item in its database table and the
content stores.

```java
public class AddNews implements Element {
    @ActiveSite HelloContentManagement site;

    public void process(Context c) {
        var t = c.template("News");
        c.generateEmptyForm(t, NewsItem.class); // generate an empty form for the NewsItem bean
        t.setBlock("content", "form");          // show the form block
        c.print(t);
        c.pause();                              // wait for form submission with continuation

        var news =
            c.parametersBean(NewsItem.class);   // create a NewsItem with the request parameters and files
        while (!news.validate()) {              // continue looping until news instance is valid
            c.generateForm(t, news);            // generate a filled in form for news instance
            t.setBlock("content", "form");      // show the form block
            c.print(t);
            c.pause();                          // wait for form submission with continuation

            news = c.parametersBean(NewsItem.class);
        }

        var manager = new ContentQueryManager<>(site.datasource, NewsItem.class);
        manager.save(news);                     // mimeType constrained properties will be stored as content
                                                // the other properties will be stored in the newsitem table

        t.setBean(news);                        // display the data that is stored in the bean instance
        
        // generate the HTML to display both the images that were generated by the CMF
        t.setValue("imageSmall", manager.getContentForHtml(news, "imageSmall", c, site.serve));
        t.setValue("imageMedium", manager.getContentForHtml(news, "imageMedium", c, site.serve));

        t.setBlock("content", "display");       // show the display block
        t.appendBlock("content", "list");       // add some links for navigation
        t.appendBlock("content", "add");
        c.print(t);
    }
}
```

## Create the `News.html` template

This section of the template will be used both by the `AddNews` element above
and by the list news route that's defined in the site below. If you need a
refresher of the relevant RIFE2 features, you can take a look at the
[templates](Bidirectional-Templates), [form generation](Form-Generation),
[validation](Validation) and [filtered template tags](Filtered-Template-Tags)
sections.

```html
<!--v content/-->
<!--b form-->
  <!--v errors:*--><!--/v-->
  <!--b errormessage:*--><!--v errormessage/--><br><!--/b-->
  <form action="{{v route:action:/}}" method="post" enctype="multipart/form-data" name="news">
    <!--v route:inputs:/-->
    <label>Title<br><!--v form:input:title-->size="50"<!--/v--></label><br>
    <label>Text<br><!--v form:textarea:text-->cols="50" rows="10"<!--/v--></label><br>
    <label>Image<br><input type="file" name="newsImage" /></label><br>
    <input type="submit" name="Submit" />
  </form>
<!--/b-->
<!--b display-->
  <h2>Title</h2>
  <p><!--v title/--></p>
  <h2>Text</h2>
  <p><!--v text/--></p>
  <h2>Image</h2>
  <div><!--v imageSmall/--></div>
  <div><!--v imageMedium/--></div>
<!--/b-->
<!--b list--><p><a href="{{v route:list/}}">List entries</a></p><!--/b-->
<!--b add--><p><a href="{{v route:add/}}">Add more</a></p><!--/b-->
<!--b spacer--><hr><!--/b-->
```

## Create the site and the `list` news element

Finally, we put everything together in a site that sets up the `serve`, `list`
and `add` routes. The `list` route is implemented as a lambda element and
reuses parts of the `News.html` template that we created above.

```java
public class HelloContentManagement extends Site {
    Datasource datasource =
        new Datasource("org.h2.Driver", "jdbc:h2:./embedded_dbs/h2/hello", "sa", "", 5);

    Route serve = get("/serve", PathInfoHandling.CAPTURE, new ServeContent(datasource));
    Route list = route("/list", c -> {
        var t = c.template("News");
        var manager = new ContentQueryManager<>(datasource, NewsItem.class);
        
        // restore 10 news items that were stored and append each one to the
        // content of the template
        for (var news : manager.restore(manager.getRestoreQuery().limit(10))) {
            // show the news data and the html to show the small image
            t.setBean(news);
            t.setValue("imageSmall", manager.getContentForHtml(news, "imageSmall", c, serve));

            t.appendBlock("content", "display");
            t.appendBlock("content", "spacer");
        }
        t.appendBlock("content", "add");
        c.print(t);
    });
    Route add = route("/add", AddNews.class);
    
    public static void main(String[] args) {
        new Server().start(new HelloContentManagement());
    }
}
```

Before the first news item can be added, the CMF structure and the
`NewsItem` table have to exist in the database, as explained in the
[Installation](Content-Query-Manager#installation) section of the Content Query
Manager. The [full example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloContentManagement.java)
does this with `install` and `remove` routes.

This example succinctly integrates many of RIFE2's features and a lot of
functionality is implemented with very little code. You'll notice that there's
no boilerplate code and that each line does exactly what the intent is for
the logic of your application.

Congrats on making it this far in the manual, you now have all the important
information to build a dynamic and rich web application with RIFE2. The next
sections discuss additional framework components that could come in handy later.

---

*Next learn more about [Credentials](Credentials)*