[htmx](https://htmx.org) lets a plain HTML page ask the server for HTML
and swap it into the DOM, so that a small response from the server can
update part of a page without a full reload, and without you having to
write any client-side rendering code. This fits RIFE2 very well, since an
element answers a request with a template, and RIFE2's
[bidirectional templates](Bidirectional-Templates) already split a page
into named blocks. Returning the fragment that htmx swaps in is then
simply a matter of printing the right block.

RIFE2 supports htmx with a set of small helpers on the element
[context](Elements). There are accessors that read the `HX-*` request
headers that htmx sends, setters that write the `HX-*` response headers
that htmx acts on, and rendering methods that send a whole page or just a
fragment. None of this ties RIFE2 to htmx though. The accessors simply
read headers, the setters simply write them, and the rendering works with
any client that swaps in HTML. htmx also isn't a dependency of RIFE2, you
add its script to your pages like you would any other.

> **NOTE:** the htmx helpers are available as of RIFE2 v1.10.

## Serving a full page or a fragment

At the heart of htmx is the idea that one URL serves a full page to a
normal visit, and just a fragment to an htmx request. In RIFE2, you do
this with `printHtmxFragment`:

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

On a normal request, the whole template will be printed. On an htmx
request, only the `list` block is printed, so the response contains
exactly the fragment that htmx swaps in, instead of a whole document that
the client would throw away.

To have the same content appear in both cases, `list` is declared as a
[block value](Bidirectional-Templates) with `<!--bv-->`. This renders the
block in place on the full page, while you can still print it by itself
as the fragment:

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

A normal request renders `<h1>Books</h1><ul>...</ul>`, and an htmx
request renders just the `<ul>...</ul>`. The element doesn't have to
branch, and you don't need `hx-select` on the client, since the server
already sends the right amount of HTML.

The page that contains the fragment does the usual htmx thing, it asks
for the URL and swaps the answer into a target:

```html
<button hx-get="/books" hx-target="#books" hx-swap="innerHTML">
    Reload
</button>
<div id="books"></div>
```

`printHtmxFragment` is simply a branch with two paths, so you can also
write it out yourself when a route needs more control, for instance to
swap a different block depending on the request:

```java
if (c.isHxRequest()) {
    c.printBlock(t, "list");
} else {
    c.print(t);
}
```

## Detecting an htmx request

`isHxRequest()` tells you whether the current request came from htmx,
by reading the `HX-Request` header that htmx sets on every request:

```java
get("/search", c -> {
    var t = c.template("search");
    // ... fill it ...
    c.varyOn("HX-Request");            // the response depends on this header
    if (c.isHxRequest()) c.printBlock(t, "results");
    else                 c.print(t);
});
```

You can get the other request headers of htmx in the same way:

| Method | Header | Value |
| --- | --- | --- |
| `isHxBoosted()` | `HX-Boosted` | the request comes from an `hx-boost`ed link or form |
| `isHxHistoryRestoreRequest()` | `HX-History-Restore-Request` | htmx is restoring a page from its history |
| `hxTarget()` | `HX-Target` | the `id` of the target element |
| `hxTriggerId()` | `HX-Trigger` | the `id` of the element that triggered the request |
| `hxTriggerName()` | `HX-Trigger-Name` | the `name` of that element |
| `hxCurrentUrl()` | `HX-Current-URL` | the browser's current URL |
| `hxPrompt()` | `HX-Prompt` | the visitor's answer to an `hx-prompt` |

These simply read the headers and don't have any side effects. When you
branch on one of them to shape the response, you should declare that with
`c.varyOn("HX-Request")`, so that a shared cache keeps the full page and the
fragment of the same URL apart, instead of serving one for the other.
`printHtmxFragment` does this for you, so you only need `varyOn` when you do
the branching yourself.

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

htmx acts on a set of `HX-*` response headers, and RIFE2 provides typed
methods to set them, so that you don't have to write the headers yourself.
They determine what the client does after it receives the response:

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

The redirect, location, push and replace methods can also take a
[route](Routing) instead of a string, so that the URL comes from the route
and keeps working when you rename it:

```java
Route books = get("/books", ...);

c.hxPushUrl(books);   // pushes the route's own URL
```

`hxNoPushUrl()` and `hxNoReplaceUrl()` send `false` instead of a URL,
which prevents the history update that an `hx-push-url` or
`hx-replace-url` attribute would otherwise perform.

You can give a client-side navigation more context, like the target to
swap into, the swap style, or values and headers for the request, through
`HxLocation`, which will send the JSON form of the header:

```java
c.hxLocation(new HxLocation(books).target("#main").swap("outerHTML"));
```

An `HxLocation` without any context is sent as the plain URL, the same
as `hxLocation(String)`. A route resolves to its absolute URL, like
`urlFor` does, which htmx accepts since it's on the same origin.

## Triggering client-side events

`hxTrigger` adds an event to the `HX-Trigger` response header, which fires
a custom event in the browser as soon as the response arrives. You'll
typically use this to tell an unrelated part of the page that something
changed, without needing an extra request:

```java
c.hxTrigger("cartUpdated");
```

When you pass a second argument, it becomes the detail of the event, and
is serialized to JSON with [RIFE2's JSON support](JSON). This works with
records, beans, maps, collections and arrays, without any annotations, and
nested beans are serialized too:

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

The calls accumulate, so that independent pieces of code can each trigger
their own event, and they'll all be sent in the same header. When there's
more than one event or a payload, the header uses the JSON object form of
htmx. Triggering the same event again replaces its payload.

`hxTriggerAfterSettle` and `hxTriggerAfterSwap` do the same for their
headers, for events that should fire later in the swap cycle of htmx, and
each header accumulates its events separately.

## Out-of-band updates

htmx can update more than the swap target with a single response. Any
element in the response that's marked with `hx-swap-oob` is pulled out and
swapped into the element with the same `id`, wherever it is on the page.
You simply give a block that attribute in the template and print it after
the main content:

```html
<!--b cartBadge--><span id="cart-badge" hx-swap-oob="true"><!--v count/--></span><!--/b-->
```

```java
c.print(mainTemplate);              // the primary swap
c.printBlock(mainTemplate, "cartBadge"); // updates the badge out of band
```

## Protecting htmx requests

RIFE2's [CSRF protection](CSRF-Protection) verifies a token on the
requests that change state. htmx sends its requests as `fetch` calls
instead of form submits, so the token is sent in a header. Once a
token is active for the page, the `context:htmxHeaders` template value
writes the `hx-headers` attribute that makes htmx add it to every request:

```html
<body {{v context:htmxHeaders/}}>
```

This renders `hx-headers='{"X-CSRF-Token":"..."}'`, and `CsrfProtected`
accepts the token from that header just like from a form field. If you'd
rather write the attribute yourself, you can also get the token by itself
as `context:csrfToken`:

```html
<body hx-headers='{"X-CSRF-Token": "{{v context:csrfToken/}}"}'>
```

## Live updates with server-sent events

For updates that the server pushes by itself, instead of answering a
request, RIFE2's [server-sent events](Server-Sent-Events) work together
with the `sse` extension of htmx. A `ServerSentEvent` can contain a
rendered template block, so that the same blocks that you use for htmx
fragments can be broadcast to every connected client:

```java
broadcaster.send(new ServerSentEvent().name("tick").templateBlock(t, "clock"));
```

```html
<div hx-ext="sse" sse-connect="/events">
    <div sse-swap="tick"></div>
</div>
```

## Testing htmx endpoints

Since an element serves both a full page and a fragment, you'll want your
tests to exercise both paths. The
[out-of-container testing](Out-of-container-Testing) API performs requests
in memory, and `MockRequest.htmx()` makes a request look like it comes
from htmx by setting the `HX-Request` header:

```java
var m = new MockConversation(new MySite());

// the whole page on a normal request
var full = m.doRequest("/books");
assertTrue(full.getText().contains("<html"));

// just the fragment on an htmx request
var fragment = m.doRequest("/books", new MockRequest().htmx());
assertFalse(fragment.getText().contains("<html"));
```

You can add other `HX-*` request headers from there, for example
`new MockRequest().htmx().header("HX-Target", "books")`.

## Caching and history

RIFE2 takes care of two details for you, so that back and forward
navigation and caching keep working correctly.

`Vary` is declared where the response diverges. `printHtmxFragment` adds
`HX-Request` and `HX-History-Restore-Request` to the `Vary` header of the
response, so that a shared cache will never give a fragment to a request
that expects a full page. The `HX-*` methods themselves simply read the
headers, so when you branch on one of them yourself, you should call
`c.varyOn(...)` to declare the same thing.

History restoration gets the full page. When htmx restores a page from
its history after a cache miss, it sends both `HX-Request` and
`HX-History-Restore-Request` and expects the whole document, since it
replaces the entire page. `printHtmxFragment` recognizes this and prints
the full page, so that a fragment can never corrupt the restored document.

---

*Next learn more about [Out-of-container Testing](Out-of-container-Testing)*
