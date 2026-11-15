[htmx](https://htmx.org) lets a plain HTML page ask the server for HTML
and swap it into the DOM, so a small server response updates part of a
page without a full reload and without writing client-side rendering
code. RIFE2 fits this model directly: an element answers a request with
a template, and RIFE2's [bidirectional templates](Bidirectional-Templates)
already split a page into named blocks, so returning the fragment htmx
swaps in is a matter of printing the right block.

The support is a set of small helpers on the element
[context](Elements): accessors that read the `HX-*` request headers htmx
sends, setters that write the `HX-*` response headers htmx acts on, and
rendering methods that send a whole page or just a fragment. None of it
couples RIFE2 to htmx. The accessors are plain header reads, the setters
plain header writes, and the rendering works with any client that swaps
in HTML. htmx is not a dependency: you add its script to your pages like
any other.

> **NOTE:** the htmx helpers are available as of RIFE2 v1.10.

## Serving a full page or a fragment

The heart of htmx is that one URL serves a full page to a normal visit
and just a fragment to an htmx request. RIFE2 expresses that with
`printHtmxFragment`:

```java
get("/books", c -> {
    var t = c.template("books");
    for (var book : findBooks()) {
        t.setValueEncoded("title", book.title());
        t.appendBlock("rows", "row");
    }
    c.printHtmxFragment(t, "list");
});
```

On a normal request the whole template is printed. On an htmx request
only the `list` block is printed, so the response carries exactly the
fragment htmx swaps in, not a whole document the client would throw away.

For the same content to appear in both cases, `list` is declared as a
[block value](Bidirectional-Templates) with `<!--bv-->`, which renders
itself in place on the full page and stays addressable as a block for
the fragment:

```html
<!DOCTYPE html>
<html>
<body>
    <h1>Books</h1>
    <!--v list/-->
</body>
</html>
<!--bv list--><ul><!--v rows/--></ul><!--/bv-->
<!--b row--><li><!--v title/--></li><!--/b-->
```

A normal request renders `<h1>Books</h1><ul>...</ul>`, an htmx request
renders just the `<ul>...</ul>`. The element does not branch, and there
is no `hx-select` on the client: the server already sends the right
amount of HTML.

The page that hosts the fragment does the usual htmx thing, it asks for
the URL and swaps the answer into a target:

```html
<button hx-get="/books" hx-target="#books" hx-swap="innerHTML">
    Reload
</button>
<div id="books"></div>
```

`printHtmxFragment` is simply the two-way branch, so you can write it out
when a route needs more control, for instance to swap a different block
depending on the request:

```java
if (c.isHxRequest()) {
    c.printBlock(t, "list");
} else {
    c.print(t);
}
```

## Detecting an htmx request

`isHxRequest()` reports whether the current request came from htmx, by
reading the `HX-Request` header that htmx sets on every request:

```java
get("/search", c -> {
    var t = c.template("search");
    // ... fill it ...
    c.varyOn("HX-Request");            // the response depends on this header
    if (c.isHxRequest()) c.printBlock(t, "results");
    else                 c.print(t);
});
```

The rest of htmx's request headers are available the same way:

| Method | Header | Value |
| --- | --- | --- |
| `isHxBoosted()` | `HX-Boosted` | the request comes from an `hx-boost`ed link or form |
| `isHxHistoryRestoreRequest()` | `HX-History-Restore-Request` | htmx is restoring a page from its history |
| `hxTarget()` | `HX-Target` | the `id` of the target element |
| `hxTriggerId()` | `HX-Trigger` | the `id` of the element that triggered the request |
| `hxTriggerName()` | `HX-Trigger-Name` | the `name` of that element |
| `hxCurrentUrl()` | `HX-Current-URL` | the browser's current URL |
| `hxPrompt()` | `HX-Prompt` | the visitor's answer to an `hx-prompt` |

These are plain reads with no side effects. When you branch on one of them
to shape the response, declare that dependency with `c.varyOn("HX-Request")`,
so a shared cache keeps the full-page and fragment variants of the same URL
apart instead of serving one for the other. `printHtmxFragment` (below) does
this for you; you only need `varyOn` when you do the branching yourself.

## Values sent with PATCH

htmx sends the values of a `PATCH` request in a urlencoded body, like those of
`POST` and `PUT`. Servlet containers only read such a body for `POST`, and Jetty
also for `PUT`, so RIFE2 reads the body of a `PATCH` request itself. Its values
are available as parameters, through `c.parameter()`, `@Parameter` and
`parametersBean()`, and `c.body()` still gives the body as it was sent:

```java
patch("/book", c -> {
    var book = c.parametersBean(Book.class);
    // ...
});
```

The limits are the same as for a form that Jetty reads, which is a body of at
most 200000 bytes with at most 1000 parameter names. A body beyond those limits
is answered with status 400, and so is a malformed escape such as `%zz`.

> **NOTE:** values sent with `PATCH` are available as parameters as of
> RIFE2 v1.11.

## Steering the browser from the response

htmx acts on a set of `HX-*` response headers, and RIFE2 sets them with
typed methods instead of raw header writes. They shape what the client
does after it receives the response:

```java
c.hxRedirect("/login");      // full-page redirect
c.hxLocation("/dashboard");  // client-side navigation, no full reload
c.hxRefresh();               // refresh the whole page
c.hxPushUrl("/books/42");    // push a new URL into the browser history
c.hxReplaceUrl("/books");    // replace the current history entry
c.hxRetarget("#errors");     // swap into a different element than the trigger
c.hxReswap("outerHTML");     // change how the response is swapped in
c.hxReselect("#fragment");   // select only part of the response to swap
```

The redirect, location, push and replace helpers also take a
[route](Routing) instead of a string, so the URL comes from the route
and survives renaming:

```java
Route books = get("/books", ...);

c.hxPushUrl(books);   // pushes the route's own URL
```

`hxNoPushUrl()` and `hxNoReplaceUrl()` send `false` instead of a URL,
which suppresses the history update that an `hx-push-url` or
`hx-replace-url` attribute would otherwise perform.

A client-side navigation can carry context, like the target to swap into,
the swap style, values or headers for the request, through `HxLocation`,
which renders the header's JSON form:

```java
c.hxLocation(new HxLocation(books).target("#main").swap("outerHTML"));
```

An `HxLocation` without any context is sent as the plain URL, the same
as `hxLocation(String)`. A route resolves to its absolute URL, like
`urlFor` does, which htmx accepts since it's on the same origin.

## Triggering client-side events

`hxTrigger` adds an event to the `HX-Trigger` response header, which fires
a custom event in the browser as soon as the response arrives. A common use
is to tell an unrelated part of the page that something changed, without an
extra request:

```java
c.hxTrigger("cartUpdated");
```

Pass a second argument and it becomes the event's detail, serialized to
JSON with [RIFE2's JSON support](JSON). A record, bean, map, collection,
or array all work, with no annotations, and nested beans serialize too:

```java
record Saved(int id, String title) {}

c.hxTrigger("bookSaved", new Saved(42, "Refactoring"));
```

The client receives it as the event detail:

```html
<script>
  document.body.addEventListener("bookSaved", e => {
      showToast("Saved " + e.detail.title);
  });
</script>
```

Calls accumulate: independent pieces of code can each trigger their own
event and they all travel in the same header, in htmx's JSON object form
when more than one event or a payload is involved. Triggering the same
event again replaces its payload.

`hxTriggerAfterSettle` and `hxTriggerAfterSwap` do the same for the
matching headers, for events that should fire later in htmx's swap cycle;
each header accumulates separately.

## Out-of-band updates

htmx can update more than the swap target in a single response: any
element in the response marked with `hx-swap-oob` is pulled out and
swapped into the element with the same `id`, wherever it is on the page.
Give a block that attribute in the template and print it after the main
content:

```html
<!--b cartBadge--><span id="cart-badge" hx-swap-oob="true"><!--v count/--></span><!--/b-->
```

```java
c.print(mainTemplate);              // the primary swap
c.printBlock(mainTemplate, "cartBadge"); // updates the badge out of band
```

## Protecting htmx requests

RIFE2's [CSRF protection](CSRF-Protection) verifies a token on
state-changing requests. htmx sends its requests as `fetch` calls rather
than form submits, so the token travels in a header. The
`context:htmxHeaders` template value writes the `hx-headers` attribute
that makes htmx add it to every request, once a token is active for the
page:

```html
<body {{v context:htmxHeaders/}}>
```

That renders `hx-headers='{"X-CSRF-Token":"..."}'`, and `CsrfProtected`
accepts the token from that header as readily as from a form field. When
you would rather write the attribute yourself, the token is also
available on its own as `context:csrfToken`:

```html
<body hx-headers='{"X-CSRF-Token": "{{v context:csrfToken/}}"}'>
```

## Live updates with server-sent events

For updates the server pushes on its own, rather than in answer to a
request, RIFE2's [server-sent events](Server-Sent-Events) pair with
htmx's `sse` extension. A `ServerSentEvent` can carry a rendered template
block, so the same blocks that serve fragments over htmx are broadcast
to every connected client:

```java
broadcaster.send(new ServerSentEvent().name("tick").templateBlock(t, "clock"));
```

```html
<div hx-ext="sse" sse-connect="/events">
    <div sse-swap="tick"></div>
</div>
```

## Testing htmx endpoints

Because an element serves both a full page and a fragment, a test wants
to exercise both paths. The [out-of-container testing](Out-of-container-Testing)
API drives requests in memory, and `MockRequest.htmx()` marks a request
as coming from htmx by setting the `HX-Request` header:

```java
var m = new MockConversation(new MySite());

// the whole page on a normal request
var full = m.doRequest("/books");
assertTrue(full.getText().contains("<html"));

// just the fragment on an htmx request
var fragment = m.doRequest("/books", new MockRequest().htmx());
assertFalse(fragment.getText().contains("<html"));
```

Other `HX-*` request headers chain from there, for example
`new MockRequest().htmx().header("HX-Target", "books")`.

## Caching and history

Two details are handled for you so back and forward navigation and
caching stay correct.

`Vary` is declared where the response diverges. `printHtmxFragment` adds
`HX-Request` and `HX-History-Restore-Request` to the response's `Vary`
header, so a shared cache never hands a fragment to a request expecting a
full page. The `HX-*` predicates themselves are plain reads; when you branch
on one by hand, call `c.varyOn(...)` to declare the same thing.

History restoration is served the full page. When htmx restores a page
from its history after a cache miss, it sends both `HX-Request` and
`HX-History-Restore-Request` and expects the whole document, since it
replaces the entire page. `printHtmxFragment` recognizes that and prints
the full page, so a fragment can never corrupt the restored document.

---

*Next learn more about [Server-Sent Events](Server-Sent-Events)*
