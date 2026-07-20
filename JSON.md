RIFE2 provides JSON parsing, generation and bean conversion in the
`rife.json` package, without any external dependencies.

## Parsing

`Json.parse()` parses any JSON document and returns the corresponding
value: a `JsonObject`, a `JsonArray`, a `String`, a `Long`, a `Double`,
a `Boolean`, or `null`. When the expected top-level structure is known,
`Json.parseObject()` and `Json.parseArray()` return it directly typed.
Invalid documents raise a `JsonParseException` that carries the line and
column of the problem.

```java
var order = Json.parseObject("""
    {"customer": "ACME", "total": 42.10, "lines": [{"sku": "A-1", "quantity": 2}]}""");
```

`JsonObject` extends `LinkedHashMap` and `JsonArray` extends `ArrayList`,
so the whole collections API is available on them. On top of that they
provide typed accessors that convert their members on retrieval:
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

JSON structures are built fluently with `set()`, and the `object()` and
`array()` methods create nested structures in place:

```java
var payload = new JsonObject()
    .set("customer", "ACME")
    .set("total", 42.10)
    .array("lines", lines -> lines
        .object(line -> line
            .set("sku", "A-1")
            .set("quantity", 2)));
```

`Json.toString()` serializes any JSON value into its compact string
representation and `Json.toPrettyString()` into a multi-line indented
one. They accept strings, numbers, booleans, `null`, maps, collections,
arrays, dates, temporals, enums, `JsonObject` and `JsonArray`. The
`toString()` of `JsonObject` and `JsonArray` returns the compact form as
well. Dates and temporals are serialized as ISO strings, and enums as
their constant names.

## Beans and records

`Json.from()` creates a JSON object from the properties of a bean, or
converts the elements of a collection. Records are converted through
their components instead of properties:

```java
var json = Json.from(product);
var array = Json.from(products);
```

`Json.toBean()` performs the reverse and fills a new bean instance with
the members of a JSON object, and `Json.toBeanList()` converts a JSON
array. Members without a matching property are ignored, nested objects
and the elements of arrays, collections and maps are converted to the
types that the properties declare, and records are instantiated through
their canonical constructor:

```java
var product = Json.toBean(Json.parseObject(document), Product.class);
```

Both directions integrate with [constraints](Constraints): properties
that are constrained as not `serialized` are excluded from `Json.from()`
and never filled in by `Json.toBean()`, and properties that are not
`editable` are never filled in either. This keeps fields like password
hashes out of JSON representations that are built from the same beans
the application persists.

Converting a bean with cyclical references raises an
`IllegalArgumentException` instead of recursing endlessly.

## JSON templates

The [template engine](Bidirectional-Templates) has a JSON template type
whose templates are looked up as `.json` files through
`TemplateFactory.JSON`. Whole JSON structures, numbers and literals are
embedded into template values with `setValue`, while string content
inside quoted positions is set with `setValueEncoded`, which escapes it
through the template's JSON encoder:

```json
{
    "username": "{{v username/}}",
    "id": {{v id/}}
}
```

`setBean()` fills the template's values from a bean through the JSON
bean handler, encoding string content and honoring the `serialized`
constraint like `Json.from()` does:

```java
var t = TemplateFactory.JSON.get("user_payload");
t.setBean(user);
c.print(t);
```

JSON templates can also be streamed as
[server-sent events](Server-Sent-Events#json-events), where their
filtered tags are resolved against the context of each receiving
connection, and the SSE event builder can serialize values directly with
its `json()` method.

---

*Next learn more about [What is bld?](https://github.com/rife2/bld/wiki)*
