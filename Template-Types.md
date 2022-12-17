RIFE2's template engine is not tied to its web engine and can be used for any
text templating purpose.

In fact, RIFE2's internal SQL abstraction layer uses the template engine to
describe structural and syntactical variations in SQL across the different
supported databases.

Other examples of using the templates without the web engine are:

* Email templating that are customized for individual users
* JSON web service payloads where data is filled in on-the-fly
* SVG image generation
* SQL query templating without using RIFE2's database layer
* ... and much more ...

## Tag syntaxes

To make this as convenient as possible, RIFE2 supports several types for the
template tag syntax:

### XML syntax
```xml
<!--i include/-->
<!--c comment-->description<!--/c-->
<!--v value-->default content<!--/v-->
<!--b block-->block content <!--v value2/--><!--/b-->
<!--bv value-->block value<!--/bv-->
<!--ba value-->block append<!--/ba-->
```

### TXT syntax
```
<!i include/>
<!c comment>description<!/c>
<!v value>default content<!/v>
<!b block>block content <!v value2/><!/b>
<!bv value>block value<!/bv>
<!ba value>block append<!/ba>
```

### Common syntax

Both the XML and the TXT syntax types also support a common tag format without
angle brackets:

```handlebars
{{!i include/}}
{{!c comment}}description{{!/c}}
{{!v value}}default content{{!/v}}
{{!b block}}block content {{!v value2/}}{{!/b}}
{{!bv value}}block value{{!/bv}}
{{!ba value}}block append{{!/ba}}
```

## Instantiating different types

RIFE2's web execution `Context` provides convenient methods to get different
types of template instances:

```java
c.template(String name)     // XML template syntax with file extension .html
c.templateTxt(String name)  // TXT template syntax with file extension .txt
c.templateXml(String name)  // XML template syntax with file extension .xml
c.templateJson(String name) // TXT template syntax with file extension .json
c.templateSvg(String name)  // XML template syntax with file extension .svg
```

Alternatively, you can use the `TemplateFactory` methods to create also create
template instances:

```java
TemplateFactory.HTML.get(String name); // XML template syntax with file extension .html
TemplateFactory.TXT.get(String name);  // TXT template syntax with file extension .txt
TemplateFactory.XML.get(String name);  // XML template syntax with file extension .xml
TemplateFactory.JSON.get(String name); // TXT template syntax with file extension .json
TemplateFactory.SVG.get(String name);  // XML template syntax with file extension .svg
TemplateFactory.SQL.get(String name);  // TXT template syntax with file extension .sql
```

## Example of JSON API templating

One of my favorite alternative uses of RIFE2's template engine is to use it for
integration with JSON REST web services.

For instance, imagine you want to subscribe someone to a MailChimp list. You
can find the REST API for that [here](https://mailchimp.com/developer/marketing/api/list-members/add-member-to-list/).
All we really need to do, is send a JSON text file with the appropriate content
to the right URL.

For instance, using this JSON template `subscribe.json`:
```json
{
  "email_address": "{{v email/}}",
  "status": "{{v status}}pending{{/v}}"
}
```

The following Java snippet will then take care of everything:

```java
var json_add = TemplateFactory.JSON.get("subscribe");
json_add.setValue("email", email);
json_add.setValue("status", status);

var response_add = HttpClient.newHttpClient()
    .send(HttpRequest.newBuilder()
        .uri(MAILCHIMP_LIST_URL)
        .POST(HttpRequest.BodyPublishers.ofString(json_add.getContent()))
        .header("Authorization", "Basic " + MAILCHIMP_API_KEY)
        .header("Content-Type", TemplateFactory.JSON.getDefaultContentType())
        .build(), HttpResponse.BodyHandlers.ofString());
```

---

*Next learn about [Standalone Templates](Standalone-Templates)*