RIFE2 provides JSON parsing, generation and bean conversion in the
`rife.json` package, so you don't need any external dependencies for that.

> **NOTE:** JSON support is available as of RIFE2 v1.10.

## Parsing

`Json.parse()` parses any JSON document and returns the corresponding
value, which can be a `JsonObject`, a `JsonArray`, a `String`, a `Long`, a
`Double`, a `Boolean`, or `null`. When you already know what the top-level
structure will be, you can use `Json.parseObject()` or `Json.parseArray()`
to get it back with the right type. An invalid document will throw a
`JsonParseException` that tells you the line and the column of the problem.

```java
var order = Json.parseObject("""
    {"customer": "ACME", "total": 42.10, "lines": [{"sku": "A-1", "quantity": 2}]}""");
```

`JsonObject` extends `LinkedHashMap` and `JsonArray` extends `ArrayList`,
so you can use the whole collections API with them. On top of that, they
provide typed accessors that convert their members when you retrieve them:
`getString`, `getInt`, `getLong`, `getDouble`, `getBoolean`, `getDate`,
`getInstant`, `getLocalDate`, `getLocalDateTime`, `getLocalTime`,
`getObject` and `getArray`, each with a variant that takes a default
value:

```java
var customer = order.getString("customer");
var total = order.getDouble("total");
var quantity = order.getArray("lines").getObject(0).getInt("quantity");
```

## Building and generating

You can build JSON structures fluently with `set()`, and the `object()`
and `array()` methods create nested structures in place:

```java
var payload = new JsonObject()
    .set("customer", "ACME")
    .set("total", 42.10)
    .array("lines", lines -> lines
        .object(line -> line
            .set("sku", "A-1")
            .set("quantity", 2)));
```

`Json.toString()` turns any JSON value into a compact string, and
`Json.toPrettyString()` into an indented one that spans multiple lines.
They accept strings, numbers, booleans, `null`, maps, collections, arrays,
dates, temporals, durations, enums, `UUID`, `Optional`, `JsonObject` and `JsonArray`. Calling `toString()`
on a `JsonObject` or a `JsonArray` will also give you the compact form.
Dates, temporals and durations are written as ISO strings, and enums as the names
of their constants. An `Optional` is written as what it contains, or as `null`
when it's empty.

## Beans and records

`Json.from()` creates a JSON object from the properties of a bean, or
converts the elements of a collection. For records, their components are
used instead of properties:

```java
var json = Json.from(product);
var array = Json.from(products);
```

`Json.toBean()` does the reverse and fills a new bean instance with the
members of a JSON object, while `Json.toBeanList()` turns a JSON array
into a list of new bean instances. Members that don't have a matching property are ignored.
Nested objects, and the elements of arrays, collections and maps, are
converted to the types that the properties declare, and records are
created through their canonical constructor:

```java
var product = Json.toBean(Json.parseObject(document), Product.class);
```

Both directions take [constraints](Constraints) into account. Properties
that are constrained as not `serialized` are left out by `Json.from()` and
never filled in by `Json.toBean()`, and properties that aren't `editable`
are never filled in either. This makes it easy to keep fields like password
hashes out of the JSON that you build from the same beans that your
application stores.

When a bean has cyclical references, the conversion will throw an
`IllegalArgumentException` instead of recursing endlessly.

## Answering with JSON

`c.printJson()` prints any of these values in an element, a bean, a record or
a list of them for instance, and sets the content type of the response:

```java
get("/products", c -> c.printJson(products));
get("/product", PathInfoHandling.MAP(m -> m.p("id")), c -> {
    var product = find(c.parameterInt("id"));
    if (product == null) {
        c.setStatus(404);
        c.printJson(Map.of("error", "There's no such product"));
    } else {
        c.printJson(product);
    }
});
```

> **NOTE:** `printJson` is available as of RIFE2 v1.11.

## JSON templates

The [template engine](Bidirectional-Templates) also has a JSON template
type, which looks up `.json` files through `TemplateFactory.JSON`. You put
whole JSON structures, numbers and literals into template values with
`setValue`, and string content inside quotes with `setValueEncoded`, which
escapes it with the JSON encoder of the template:

```json
{
    "username": "{{v username/}}",
    "id": {{v id/}}
}
```

`setBean()` fills the values of the template from a bean, encoding the
string content and honoring the `serialized` constraint, like `Json.from()`
does:

```java
var t = TemplateFactory.JSON.get("user_payload");
t.setBean(user);
c.print(t);
```

JSON templates can also be streamed as
[server-sent events](Server-Sent-Events#json-events), in which case their
filtered tags are resolved for each connection that receives them. The
event builder can also serialize values directly with its `json()` method.

---

*Next learn more about [MCP Server](MCP-Server)*
