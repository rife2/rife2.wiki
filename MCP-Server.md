The Model Context Protocol (MCP) lets AI models like Claude use your
application. An MCP server offers tools, which are functions that a model can
call with arguments, and resources, which are texts that it can read. With
RIFE2 you describe your tools in Java and serve them at a route of your site,
next to its pages and with the same users, database and code.

MCP support doesn't need any additional dependencies.

> **NOTE:** MCP support is available as of RIFE2 v1.11. It's experimental and
> its API may still change.

## A first server

A tool has a name, a description, a schema of its arguments and a handler
that does the work:

```java
import rife.engine.*;
import rife.json.Json;
import rife.mcp.*;
import java.util.Map;

public class ShopSite extends Site {
    final Products products = new Products();

    final McpServer mcp = new McpServer("shop", "1.0")
        .instructions("Finds products in the shop and tells how many are left.")
        .tool("find_products", t -> t
            .description("Lists the products whose name contains a text")
            .input(Json.parseObject("""
                {"type": "object", "required": ["text"], "additionalProperties": false,
                 "properties": {
                   "text": {"type": "string", "minLength": 1, "description": "A part of the name"},
                   "limit": {"type": "integer", "minimum": 1, "maximum": 50, "description": "10 when left out"}}}"""))
            .readOnly(true)
            .handler(call -> {
                var args = call.arguments();
                var found = products.find(args.getString("text"), args.getInt("limit", 10));
                return McpResult.json(Map.of("products", found));
            }));

    public void setup() {
        route("/mcp", new McpElement(mcp));
    }

    public static void main(String[] args) {
        new Server().start(new ShopSite());
    }
}
```

Use `route` and not `post`, so that `McpElement` can also answer the methods
that the protocol doesn't have.

When your site runs on your own computer, this is how you add it to Claude
Code:

```console
claude mcp add --transport http shop http://localhost:8080/mcp
```

> **NOTE:** everybody who can reach your site can use all the tools of this
> example. That's fine for a public catalog, or while you're developing. Read
> [Who can use it](#who-can-use-it) before you publish anything else.

## Describing a tool

A model only knows about your tool what you tell it. The description says what
the tool does and when to use it, and each argument can have its own
description in the schema. The `instructions` of the server tell how its tools
belong together.

The schema of the arguments is
[JSON Schema](https://json-schema.org/understanding-json-schema/), and its type
is always `object`. A tool without a schema doesn't accept any arguments.

RIFE2 checks the arguments against the schema before it calls your handler. When something is wrong, the model gets to read what it is, for
instance `limit has to be from 1 to 50`, and can correct its call. These are
the parts of JSON Schema that you can use:

| For | Keywords |
|---|---|
| Any value | `type`, `enum`, `const`, `anyOf`, `oneOf` |
| Objects | `properties`, `required`, `additionalProperties`, `minProperties`, `maxProperties` |
| Lists | `items`, `minItems`, `maxItems`, `uniqueItems` |
| Texts | `minLength`, `maxLength`, `pattern` |
| Numbers | `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` |

Keywords that only describe, like `description`, `title`, `default`,
`examples` and `format`, are passed on to the model and aren't checked. Other
keywords, like `$ref` and `allOf`, are refused when you add the tool, since
the model would otherwise be told about a rule that nobody checks.

Note that `default` doesn't fill in a value. Read an argument that can be left
out with its default, like `getInt("limit", 10)`.

The arguments are a [`JsonObject`](JSON), or a bean or a record with
`Json.toBean(call.arguments(), Search.class)`. When you read one as something
that it can't be, like `getLocalDate` for `2026-02-30` or `getInt` for a number
that's too large, the model is told so. What `Json.toBean` can't convert is an
internal error, so read what a model can easily get wrong yourself.

Numbers in JSON have no more precision than a `double`. Let a model send an
amount of money as a text with a `pattern`, and read it with
`new BigDecimal(call.arguments().getString("amount"))`.

An argument can have several forms, like the steps of editing a photo. Give each
form a property with its own text as `const` and make it required, so that the model is
told what's wrong with the form that it meant:

```java
"steps": {"type": "array", "items": {"oneOf": [
  {"type": "object", "required": ["do", "degrees"], "additionalProperties": false,
   "properties": {"do": {"const": "rotate"}, "degrees": {"enum": [90, 180, 270]}}},
  {"type": "object", "required": ["do", "width"], "additionalProperties": false,
   "properties": {"do": {"const": "resize"}, "width": {"type": "integer", "minimum": 1}}}]}}
```

A few hints help the application of the user to decide when to ask for
permission: `readOnly(true)` for a tool that doesn't change anything,
`destructive(false)` for one that only adds, `idempotent(true)` when calling
it again changes nothing more, and `openWorld(false)` when it only works with
your own data. They're hints and don't enforce anything.

## Results and errors

A handler returns an `McpResult`:

```java
// a text
return McpResult.text("There are 3 left.");

// structured data, from a map, a list, a bean, a record or a JsonObject
return McpResult.json(Map.of("left", 3));

// structured data with your own text beside it
return McpResult.json(Map.of("left", 3), "There are 3 left.");
```

Use an object or a map for structured data, since clients on a revision of the
protocol before 2026-07-28 only get the text of a list. What a bean gives is
described in [JSON](JSON). You can describe structured
data with an `output` schema. RIFE2 then checks each result, and when it
doesn't match, the client gets an error and your log tells what's wrong.

When a tool can't do what was asked, throw an `McpToolException`. The model
reads its message, so write what it can do about it:

```java
if (product == null) {
    throw new McpToolException("There's no product " + id + ", find_products gives the ids.");
}
```

Any other exception is logged, and the client is only told that there was an
internal error, so that nothing about your application leaks out.

A result can also show an image:

```java
return McpResult.json(sales).image("image/png", png);
```

`content` adds the other kinds of blocks that the protocol has, like a link to a
resource.

## Resources

A resource is a text or a file with its own URI, like a manual or a photo. The
application that a person uses decides when to read it, a model can't always do
that by itself. When a model has to be able to get something, make it a tool.

```java
mcp.resource(new McpResource("shop://opening-hours", "opening-hours")
    .description("When the shop is open")
    .mimeType("text/plain")
    .reader(call -> hours.asText()));
```

The reader runs each time the resource is read. When it returns `null`, the
client is told that the resource doesn't exist. Use `binaryReader` instead of
`reader` for bytes.

Resources that come and go, or that are too many to list, are looked up by their
URI:

```java
mcp.unlistedResources(uri -> {
    var photo = photos.withUri(uri);
    return photo == null ? null : new McpResource(uri, photo.name())
        .mimeType("image/png")
        .binaryReader(call -> photo.bytes());
});
```

They aren't in the list that clients get, so let a tool answer with their URIs.
The lookup doesn't know who's asking, but the reader does: check there whether
the user can have it, and return `null` otherwise.

## Who can use it

`McpElement` doesn't check who's calling. Put
[`TokenAuthenticated`](Protected-Routes#tokens-for-programs) in front of it to
only let the users of your site in. A user creates a token on your site and
gives it to the application that they use MCP with:

```java
public class ShopSite extends Site {
    final Datasource datasource = new Datasource( /* ... */ );
    final DatabaseSessionValidator validator = DatabaseSessionValidatorFactory.instance(datasource);
    final DatabaseTokens tokens = DatabaseTokensFactory.instance(datasource);
    final AuthConfig auth = new AuthConfig(validator);

    final McpServer mcp = new McpServer("shop", "1.0")
        .tool("my_orders", t -> t
            .description("Lists the orders of the user")
            .readOnly(true)
            .handler(call -> {
                var user = auth.identityAttribute(McpElement.context(call));
                return McpResult.json(Map.of("orders", orders.of(user.getLogin())));
            }));

    public void setup() {
        group(new Router() {
            public void setup() {
                before(new TokenAuthenticated(auth, tokens));
                route("/mcp", new McpElement(mcp));
            }
        });
    }
}
```

Create the table of the tokens once with `tokens.install()`.

`McpElement.context(call)` is the context of the request that a call arrived
with. `TokenAuthenticated.token(c)` gives the token of that request, whose name
tells the user which program made the call.

A tool that isn't for everybody says who it's for. The others don't get it in
their list and can't call it:

```java
.tool("cancel_order", t -> t
    .description("Cancels an order")
    .availableTo(call -> auth.identityAttribute(McpElement.context(call)).getAttributes().isInRole("employee"))
    .handler(call -> ...))
```

In Claude Code, the token goes in a header:

```console
claude mcp add --transport http shop https://shop.example/mcp \
  --header "Authorization: Bearer rife2_..."
```

Don't put `McpElement` behind the `Authenticated` element of your pages. A
browser sends its cookie by itself, also when another site makes the request.
It also can't be in a router that has [`CsrfProtected`](CSRF-Protection) in
front, because MCP clients have no CSRF token. When that's the router of your
whole site, [leave the route out](CSRF-Protection#leaving-out-a-route).

A client that can only log in through OAuth can't use a token. RIFE2 has no
OAuth server.

## Calls from a web page

Programs like Claude Code can always reach your server. A page in a browser is
refused, since any site that somebody visits could otherwise use an MCP server
that runs on their computer or in their network. You allow the pages that
should have access:

```java
route("/mcp", new McpElement(mcp)
    .origins("https://chat.example.com")  // the pages of this site
    .localOrigins(true));                 // the pages of localhost, for test tools
```

This also goes for the pages of your own site. With `TokenAuthenticated` in
front, only those can have access: for the pages of another site, a browser first
asks for permission without sending the token, and that's refused.

A request that's refused for its origin, its method, its type or its length gets
an answer that says why. Override `refused` in a subclass of `McpElement` to log
it.

## Calls that take a while

A handler can tell how far it is. The client only receives it when it asked
for progress, and sending it does nothing otherwise:

```java
.handler(call -> {
    var done = 0;
    for (var product : list) {
        if (call.isCancelled()) {
            break;
        }
        index(product);
        call.progress(++done, list.size(), "Indexed " + product.getName());
    }
    return McpResult.text("Indexed " + done + " products.");
})
```

A plain answer turns into an event stream as soon as `progress` is called, when
the client accepts `text/event-stream`. Use `streaming(false)` on the element
when a proxy in front of your site can't handle that. Clients then get no
progress, and many give up after a minute without any.

When `isCancelled` becomes `true` depends on how the client is connected:

| Client | The user cancels | The client is gone |
|---|---|---|
| Standard input and output | at once | when something is sent |
| HTTP, revision 2026-07-28 | within seconds, see below | within seconds, see below |
| HTTP, earlier revisions | at once | never |

Clients on revision 2026-07-28 close the connection to cancel a call. RIFE2 only
notices that when it sends something, so call `progress` regularly, also for a
client that didn't ask for it. With `streaming(false)` such a call can't be
cancelled, nor behind a proxy that keeps its own connection open. On
the earlier revisions, a user can only cancel when the message reaches the same
instance of your application, and when the client sends the `Mcp-Session-Id`
header that it got from `initialize` with every request, like clients do. Think
of that header when you try it with `curl` or in a test.

A handler that waits for something can't check `isCancelled`. Tell what has to
happen instead, and RIFE2 checks the connection while it waits. The action has to
be quick, since other messages can be waiting for it:

```java
.handler(call -> {
    var export = exporter.start();
    call.onCancelled(export::stop);
    return McpResult.text(export.await());
})
```

A call runs for as long as your handler does. Give work that can take long its
own limit, and use a `Semaphore` when only a few can run together:

```java
if (!exports.tryAcquire()) {
    throw new McpToolException("Three exports are already running, try again in a minute.");
}
try {
    return export(call);
} finally {
    exports.release();
}
```

For work that takes longer than a client wants to wait, let one tool start it
and let another tell how far it is. The answer of each has to say what the model
does next:

```java
.tool("start_report", t -> t
    .description("Starts a report of the sales, report_status gives the result")
    .handler(call -> {
        var id = reports.start();
        return McpResult.text("Report " + id + " takes about 5 minutes. Call report_status with this id.");
    }))
.tool("report_status", t -> t
    .description("Tells how far a report is, and gives it when it's ready")
    .input(Json.parseObject("""
        {"type": "object", "required": ["id"], "properties": {"id": {"type": "string"}}}"""))
    .readOnly(true)
    .handler(call -> {
        var report = reports.get(call.arguments().getString("id"));
        if (report == null) {
            throw new McpToolException("There's no such report, start_report makes one.");
        }
        return McpResult.text(report.isReady() ? report.text() : "Not ready yet, ask again in a minute.");
    }))
```

## Testing

The `answer` method of a server handles a message without a site or a client,
so you can test your tools directly:

```java
var answer = Json.parseObject(site.mcp.answer("""
    {"jsonrpc": "2.0", "id": 1, "method": "tools/call",
     "params": {"name": "find_products", "arguments": {"text": "lamp"}}}"""));
var result = answer.getObject("result");
assertFalse(result.getBoolean("isError"));
assertEquals(2, result.getObject("structuredContent").getArray("products").size());
```

Messages that a handler sends before its answer, like progress, aren't part of
that. There's also no request, so `McpElement.context(call)` returns `null`. A
tool that gets its user from there fails, and one that's `availableTo` such a
user is hidden. Use
[`MockConversation`](Out-of-container-Testing) for tools that need it, and to
test your tokens and roles:

```java
var response = new MockConversation(site).doRequest("/mcp", new MockRequest()
    .method(RequestMethod.POST)
    .header("Content-Type", "application/json")
    .header("MCP-Protocol-Version", "2025-11-25")
    .header("Authorization", "Bearer " + token)
    .body("""
        {"jsonrpc": "2.0", "id": 1, "method": "tools/call",
         "params": {"name": "my_orders"}}"""));
assertEquals(200, response.getStatus());
```

A token for a test is made with the same manager that your site uses. An empty
database first needs the tables of its users, its sessions and its tokens:

```java
site.validator.getCredentialsManager().install();
site.validator.getSessionManager().install();
site.tokens.install();
site.validator.getCredentialsManager().addUser("annette", new RoleUserAttributes("secret"));
var user = new RoleUserIdentity("annette", site.validator.getCredentialsManager().getAttributes("annette"));
var token = site.tokens.createToken(user, "test", null);
```

You can also send a request yourself. The header with the revision is required:

```console
curl http://localhost:8080/mcp \
  -H "Content-Type: application/json" -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

The revision 2026-07-28 needs more headers, and its version and the capabilities
of the client in each request. This also shows the progress of a call, since it
accepts a stream and has a `progressToken`:

```console
curl -N http://localhost:8080/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2026-07-28" -H "Mcp-Method: tools/call" -H "Mcp-Name: find_products" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/call", "params": {
        "name": "find_products", "arguments": {"text": "lamp"},
        "_meta": {"progressToken": 1,
                  "io.modelcontextprotocol/protocolVersion": "2026-07-28",
                  "io.modelcontextprotocol/clientCapabilities": {}}}}'
```

To try your server by hand, use Claude Code, or the
[MCP Inspector](https://github.com/modelcontextprotocol/inspector) with
`npx @modelcontextprotocol/inspector`.

## Programs that run on the computer of the user

An MCP server can also be a program that the client starts itself, and that it
talks to over standard input and output. The same `McpServer` works for that:

```java
public static void main(String[] args)
throws IOException {
    var out = System.out;
    System.setOut(System.err);
    new McpStdio(server).serve(System.in, out);
}
```

Only messages can be printed to standard output, and the second line makes sure
that nothing else is. Calls run one at a time, `workers(4)` lets four run
together. A call that's cancelled keeps the others waiting until its handler
returns.

The program ends when the client closes its input and the last calls are done.
With `finishWithin(Duration.ofMinutes(1))`, the calls that still run after a
minute are cancelled, so that the program doesn't stay behind when the client
crashed.

## What's supported

RIFE2 answers the revisions 2026-07-28, 2025-11-25 and 2025-06-18 of the
protocol. Prompts, resource templates, subscriptions, and requests from the
server to the client aren't supported. Log messages with `call.log` only reach
clients over standard input and output, and clients on revision 2026-07-28 that
ask for them. No request depends on an earlier one, so you can run several
instances of your application behind a load balancer.

A request can be at most 1 MB, which you change with `maxRequestLength` on the
element. The lists of tools and resources aren't cached by clients unless you
allow it on the `McpServer` with `cacheLists`, or with `cacheListsShared` when
proxies can keep them too.

---

*Next learn more about [What is bld?](https://github.com/rife2/bld/wiki)*
