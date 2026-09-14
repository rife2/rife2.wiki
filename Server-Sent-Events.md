Server-sent events (SSE) let your web application push live updates to
browsers over a plain HTTP connection: progress reports, notifications,
tickers, dashboards, or HTML fragments that update parts of a page as
things happen on the server.

SSE support is part of RIFE2's web engine and doesn't require any
additional dependencies. An event stream is a regular route, so type-safe
URL generation, authentication, sessions, filtered template tags, and
out-of-container testing apply to it like to any other route. RIFE2
handles the protocol details: the response headers, disabling of buffering
and compression, immediate flushing of each event, multi-line data
framing, and reconnection support.

> **NOTE:** server-sent events are available as of RIFE2 v1.10.

## Streaming from an element

Calling `sse()` on the element context turns the response into an
event stream. The headers are immediately sent to the client, and the
connection stays open for as long as your element is executing:

```java
public class HelloSse extends Site {
    public void setup() {
        get("/events", c -> {
            var sse = c.sse();
            while (sse.isOpen()) {
                sse.send(new ServerSentEvent().name("tick").data(LocalTime.now().toString()));
                Thread.sleep(1000);
            }
        });
    }
}
```

RIFE2's embedded server automatically uses virtual threads on Java 21 and
later, so each open event stream occupies a virtual thread instead of a
platform thread, and this blocking style doesn't limit the number of
concurrent streams.

When the client disconnects, the next `send()` fails, `isOpen()` turns
`false`, and your element returns.

## Building events

Events are built fluently with `ServerSentEvent`, all fields are optional
and only appear on the wire when set:

```java
sse.send(new ServerSentEvent()
    .name("update")       // the event name browsers listen for
    .id("42")             // used by browsers for reconnection
    .retry(5000)          // reconnection delay in milliseconds
    .data("first line\nsecond line"));  // becomes multiple data: fields
```

Convenience methods are available for the common cases:

```java
sse.send("just some data");     // an unnamed data-only event
sse.comment("keep-alive");      // a comment line, invisible to listeners
```

The `id` and `retry` fields drive the browser behavior that is described
in [Reconnection support](#reconnection-support).

## Broadcasting to many clients

When events originate elsewhere in the application, the element doesn't
need to stay in control of the connection. Passing an
`SseBroadcaster` to `sse()` detaches the connection from
the element: the element returns immediately, the connection stays open,
and events can be sent to all connected clients from other parts of the
application, like another element, a [scheduler](Scheduler) task, a
[workflow](Workflow-Continuations), or any other thread:

```java
public class NewsSite extends Site {
    final SseBroadcaster news = new SseBroadcaster();

    Route events = get("/news", c -> c.sse(news));
    Route publish = post("/publish", c -> {
        news.send(new ServerSentEvent().name("headline").data(c.parameter("title")));
        c.print("published to " + news.connectionCount() + " readers");
    });
}
```

Connections whose clients have disconnected are automatically removed when
sending to them fails. Broadcasting a periodic heartbeat comment both
keeps intermediaries from closing idle connections and reaps disconnected
ones:

```java
news.comment("keep-alive");
```

Instead of scheduling this yourself, the broadcaster can send the comment
at a fixed interval on a daemon thread:

```java
news.heartbeat(Duration.ofSeconds(15));
```

`stopHeartbeat()` ends the heartbeat without affecting the connections or
the event history.

Sends are blocking writes: a client that stops reading without
disconnecting stalls the sending thread instead of failing the write, and
the heartbeat can't reap such a connection since it queues behind the same
stalled write. The servlet container's connection timeout is what bounds
this, so configure it, with the embedded servers through
`Server.connectionIdleTimeout(ms)` or `TomcatServer.connectionTimeout(ms)`,
and keep it longer than the heartbeat interval, so that healthy idle
streams are kept alive. The embedded Jetty server closes connections that
are idle for 30 seconds by default and embedded Tomcat uses 60 seconds,
so with the Jetty default a 15 second heartbeat is appropriate, while a
30 second heartbeat races the timeout.

Closing the broadcaster ends all its open connections and stops the
heartbeat:

```java
news.close();
```

A natural place for this is the router's `destroy()` method, which RIFE2
calls when the web application tears down, both on the top-level site and
on every router that was added with `group()`.

### Targeting connections

Events can also be sent to a subset of the connections by providing a
filter. The filter receives each connection and can inspect its context,
which is the context of the request that established the connection, to decide
whether it should receive the event. Combined with the
[authentication](Authentication-Sessions) `Identified` element, this
enables per-user or per-role pushes:

```java
broadcaster.send(new ServerSentEvent().name("alert").data("admins only"),
    connection -> {
        var identity = Identified.getIdentity(connection.context());
        return identity != null && identity.getAttributes().isInRole("admin");
    });
```

A connection's context is the request that established it, so the
authentication state and the parameters that a filter sees are those from
the moment the client connected. A stream isn't automatically ended by a
logout. Connections whose context is no longer appropriate can be
terminated with the same kind of filter:

```java
broadcaster.close(connection -> {
    var identity = Identified.getIdentity(connection.context());
    return identity != null && identity.getLogin().equals(login);
});
```

## JSON events

For clients that consume the stream with JavaScript instead of htmx,
events can carry JSON data. The `json()` builder method serializes any
value with [RIFE2's JSON support](JSON); beans and records are
converted to JSON objects of their properties:

```java
broadcaster.send(new ServerSentEvent().name("update").json(task));
```

```js
source.addEventListener("update", (event) => {
    const task = JSON.parse(event.data);
});
```

Compact JSON contains no line breaks, so the payload is always a single
`data` field, regardless of the values inside.

Both event bridges have a JSON variant of their default conversions.
`SseGqmBridge.json()` transmits inserted and updated beans as JSON
objects, and deletions as `{"id": n}`; `SseWorkflowBridge.json()` transmits
workflow event data as JSON with the event type as the SSE event name:

```java
manager.addListener(SseGqmBridge.json(broadcaster));
workflow.addListener(SseWorkflowBridge.json(broadcaster));
```

The out-of-container testing API parses JSON events back into typed
values with `getDataAsJsonObject()` and `getDataAsBean()`:

```java
var event = m.doRequest("/events").getEvents().get(0);
assertEquals("ACME", event.getDataAsBean(Product.class).getName());
```

JSON payloads can also be maintained as template files: the SSE template
path is factory-agnostic, so a `TemplateFactory.JSON` template flows
through `template()` and `templateBlock()` like an HTML one, with
`setBean()` filling the values through the JSON bean handler and the
filtered tags resolved against the context of each receiving connection:

```java
var t = TemplateFactory.JSON.get("stock_update");
t.setBean(stock);
broadcaster.send(new ServerSentEvent().name("stock").template(t));
```

## HTML fragments as event data

An event can use a [template](Bidirectional-Templates) as its data with
`template()`. The template is processed exactly like `c.print(template)`
would, with all the
[filtered template tags](Filtered-Template-Tags), like `route:`, `auth:`,
`param:` and `cookie:`, resolved against the context of each receiving
connection.
Event payloads can thus be maintained as regular HTML template files:

```java
var t = c.template("stock_row");
t.setValueEncoded("symbol", symbol);
t.setValueEncoded("price", price);
sse.send(new ServerSentEvent().name("stock").template(t));
```

With `templateBlock()`, an event can use the content of a single template
block instead of the whole template. This allows a page and the event
fragments that update it to be maintained in the same template file: the
page renders a block in place for the initial state, and the event stream
re-renders that same block with new values. Both variants also exist as
`send()` methods on the connection and the broadcaster:

```java
sse.send(t, "stock_row");                                        // one block
sse.send(new ServerSentEvent().name("stock").templateBlock(t, "stock_row"));
```

This can be used together with [htmx](https://htmx.org) and its
[SSE extension](https://htmx.org/extensions/sse/), which swap
server-rendered fragments into the page. The complete
[HelloSse example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSse.java)
implements a live server clock with the single-file pattern:

```java
public class HelloSse extends Site {
    final SseBroadcaster broadcaster = new SseBroadcaster();

    Route clock = get("/clock", c -> c.sse(broadcaster));
    Route page = get("/", c -> {
        var t = c.template("HelloSse");
        t.setValueEncoded("time", TIME_FORMAT.format(LocalTime.now()));
        t.setBlock("clock_row", "clock_row");
        c.print(t);
    });

    public void setup() {
        var ticker = Executors.newSingleThreadScheduledExecutor();
        ticker.scheduleAtFixedRate(() -> {
            var t = TemplateFactory.HTML.get("HelloSse");
            t.setValueEncoded("time", TIME_FORMAT.format(LocalTime.now()));
            broadcaster.send(new ServerSentEvent().name("clock").templateBlock(t, "clock_row"));
        }, 1, 1, TimeUnit.SECONDS);
    }
}
```

The `HelloSse.html` template contains the page, the `clock_row` block that
is rendered in place for the initial page load and streamed as events
afterwards, and connects to the stream with a `route:` tag, so the URL is
generated from the route definition:

```html
<script src="https://unpkg.com/htmx.org@2.0.4"></script>
<script src="https://unpkg.com/htmx-ext-sse@2.2.3"></script>

<div hx-ext="sse" sse-connect="{{v route:clock/}}" sse-swap="clock">
    <!--v clock_row/-->
</div>
<!--b clock_row--><p>The server time is <strong><!--v time/--></strong></p><!--/b-->
```

The initial page load shows the current server time, and every second each
connected browser replaces the content of the `div` with the newly
rendered block. The initial render and every update come from the same
markup, and since the events contain server-rendered HTML, no client-side
templating is involved.

## Broadcasting database changes

The [generic query manager](Generic-Query-Manager) notifies listeners of
the data changes that pass through it. The `SseGqmBridge` registers as
such a listener and sends every inserted, updated and deleted bean to all
connected SSE clients:

```java
var products = GenericQueryManagerFactory.instance(datasource, Product.class);
products.addListener(new SseGqmBridge<>(broadcaster));
```

By default, the operation name, which is `inserted`, `updated` or `deleted`,
becomes the SSE event name, and the string representation of the bean, or
of the object ID for deletions, becomes the SSE event data. Each
operation's conversion can be customized individually, and since the query
manager works with beans, `setBean()` can fill a template fragment
directly:

```java
products.addListener(new SseGqmBridge<Product>(broadcaster)
    .onInserted(product -> {
        var t = TemplateFactory.HTML.get("catalog");
        t.setBean(product);
        return new ServerSentEvent().name("product").templateBlock(t, "product_row");
    })
    .onDeleted(objectId -> null));  // don't broadcast deletions
```

With this in place, saving a bean anywhere in the application updates the
list in every connected browser. Restoring beans doesn't broadcast events,
and the bridge only observes changes that are made through the query
manager it is registered with. Modifications that reach the database in
other ways are not broadcast.

The bridge is notified after the database operation has completed, so a
failure in the conversion or the broadcast can't affect the result of a
change that has already happened: such failures don't propagate to the
`save()` or `delete()` call; they are logged to the `rife.engine` logger.
You can provide your own handling with `onError()`, which replaces the
logging:

```java
products.addListener(new SseGqmBridge<Product>(broadcaster)
    .onError(error -> {
        // handle the conversion or broadcast failure
    }));
```

The error listener is executed on the thread that performed the database
operation. A failure inside the listener can't affect that operation either;
it is logged together with the failure that the listener received.

The
[HelloSseDatabase example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSseDatabase.java)
implements a shared task list where all three operations map to different
htmx behaviors: inserted rows are appended to the list, updated rows
replace themselves through an out-of-band swap, and deleted rows remove
themselves with an out-of-band delete. The example versions its schema
with declarative `DbMigrations` instead of calling `install()` directly,
storing the migration state in the same database.

## Broadcasting on a schedule

For periodic broadcasts, the [scheduler](Scheduler) can drive a
broadcaster with cron-like frequencies. Since the executor is the only
scheduler component needed here, the in-memory scheduling variant doesn't
require any database setup:

```java
public class TickerSite extends Site {
    final SseBroadcaster broadcaster = new SseBroadcaster();
    final Scheduler scheduler = new MemoryScheduling().createScheduler();

    Route events = get("/events", c -> c.sse(broadcaster));

    public class TickerExecutor extends Executor {
        public boolean executeTask(Task task) {
            var t = TemplateFactory.HTML.get("ticker");
            t.setValueEncoded("time", LocalTime.now().toString());
            broadcaster.send(new ServerSentEvent().name("tick").templateBlock(t, "tick_row"));
            return true;
        }
    }

    public void setup() {
        var executor = new TickerExecutor();
        scheduler.addExecutor(executor);
        scheduler.addTask(executor.createTask().frequency(Frequency.MINUTELY));
        scheduler.start();
    }
}
```

Scheduler frequencies have minute granularity. For sub-minute intervals,
like the seconds-based clock in the
[HelloSse example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSse.java),
a plain `ScheduledExecutorService` is the simpler choice; the scheduler
brings cron-like scheduling and, with database-backed scheduling, task
persistence across restarts.

## Broadcasting workflow events

RIFE2's [workflow engine](Workflow-Continuations) coordinates work through
events. The `SseWorkflowBridge` registers as a workflow listener and sends
every event that's triggered in the workflow to all connected SSE clients:

```java
workflow.addListener(new SseWorkflowBridge(broadcaster));
```

By default, the string representation of the workflow event type becomes
the SSE event name and the event data becomes the SSE data. A custom
converter can change this conversion, render template fragments, or filter
events by returning `null`:

```java
workflow.addListener(new SseWorkflowBridge(broadcaster, event -> {
    if (event.getType() != OrderEvents.SHIPPED) return null;
    var t = TemplateFactory.HTML.get("order_shipped");
    t.setValueEncoded("order", event.getData());
    return new ServerSentEvent().name("shipped").template(t);
}));
```

This allows work that's [coordinated through the workflow](Work-Coordination)
to report its progress to browsers while it executes. The
[HelloSseWorkflow example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSseWorkflow.java)
implements a workflow-driven countdown whose progress is streamed as
template block fragments.

## Reconnection support

Browsers automatically reconnect to SSE streams that get interrupted, and
send along the ID of the last event they received. Enabling event history
on a broadcaster replays the missed events to reconnecting clients:

```java
final SseBroadcaster news = new SseBroadcaster().history(100);
```

With history enabled, the broadcaster assigns the SSE ID of every event
that carries a name, data or a template, and buffers the last `capacity`
of them, with template data captured at the moment of broadcasting. IDs
are composed of an epoch that identifies the broadcaster instance and a
monotonically increasing sequence number, so an ID from before an
application restart can't be mistaken for a position in the new
instance's sequence. When a client reconnects, the buffered events after
its last received ID are replayed before it rejoins the live stream. Events that were targeted with a filter are only replayed
to connections that match the filter, and heartbeat comments are neither
buffered nor given IDs.

Application-assigned event IDs and broadcaster history are alternative
reconnection strategies that can't be combined: sending an event that
carries its own `id()` through a broadcaster with history fails with an
`IllegalArgumentException`.

Only events that are sent through the broadcaster are part of the history,
events that are sent directly to an individual connection bypass it. When
multiple threads broadcast concurrently, the order in which their events
reach an individual connection isn't guaranteed, and such events can be
delivered again after a reconnection; events that are broadcast
sequentially from a single thread always arrive in order.

### Closing the initial connection gap

Browsers only transmit their last event ID when they *re*connect, so the
events that occur between the rendering of a page and the establishment of
its stream would normally be missed. To close that gap, embed the ID of
the most recently sent event in the stream URL, which is honored the same
way as the reconnection header:

```java
t.setValue("lastEventId", broadcaster.lastEventId());
```

```html
<body hx-ext="sse" sse-connect="{{v route:events/}}?lastEventId={{v lastEventId/}}">
```

The embedded ID and the rendered data need to be captured atomically with
respect to the mutations that broadcast events: an event that's sent
between reading `lastEventId()` and querying the data would otherwise both
be part of the rendered page and be replayed when the stream connects. The
[HelloSseDatabase example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSseDatabase.java)
uses this pattern with a shared lock around its mutations and its page
render, so tasks that are saved while a page is loading are replayed when
its stream connects without being duplicated.

### Sizing and tuning the history

The history covers the events that can occur during the longest
disconnection that should be bridged seamlessly, so its capacity is the
peak event rate multiplied by that window, with some safety margin. A
ticker at one event per second needs around 250 to bridge two minutes,
while a task board with a few events per minute covers hours with 100. For
high-frequency broadcasters, replaying a long gap can be heavier for the
client than re-rendering, so a smaller window with a full page refresh as
fallback is often preferable. When a client reconnects after missing more
events than the history contains, nothing is replayed: the application's
initial page render is the fallback that covers those cases, as well as
application restarts, since the history is kept in memory. Reconnections
with an ID from before a restart are counted as gaps in the statistics,
like evicted windows. Since the reconnection ID is provided by the client,
each reconnection can request up to `capacity` events to be replayed, so
keep the capacity proportionate for streams that are accessible without
authentication.

`historyStats()` reports how the history is performing, and can for
instance be exposed on a route during development:

```java
Route stats = get("/sse-stats", c -> c.print(broadcaster.historyStats()));
```

```
capacity: 100, buffered: 100, ids: 1475..1574, replays: 212, gaps: 3, max missed events: 340
```

The two numbers that matter for tuning are `gaps`, the reconnections that
couldn't be replayed because the events had already been evicted, and
`max missed events`, the largest number of events any reconnecting client had
missed. A capacity of about twice the maximum miss covers every
reconnection that has been observed. Every gap is also logged to the
`rife.engine` logger with the capacity that would have covered it.

Since mock broadcasts are synchronous, the sizing promise can be encoded
as a test instead of being discovered at runtime:

```java
// broadcast 200 events, reconnect from before them, assert no gap
var response = m.doRequest("/events", new MockRequest().header("Last-Event-ID", firstId));
assertEquals(200, response.getEvents().size());
assertEquals(0, broadcaster.historyStats().gaps());
```

For element-controlled streams without a broadcaster, `sse.lastEventId()`
provides the client's last received ID for application-managed replay. The
reconnection delay can be tuned by sending `retry(milliseconds)` on any
event.

## Cross-origin streams

`EventSource` is subject to the same-origin policy. When the stream lives
on a different origin than the page, which is a common setup during SPA
development with a separate front-end dev server, the SSE route needs to
send CORS headers, which RIFE2 doesn't add automatically. A `before()`
element can provide them for a group of routes:

```java
before(c -> c.setHeader("Access-Control-Allow-Origin", "https://app.example.com"));
```

Cookies are only transmitted when the `EventSource` is created with
`{ withCredentials: true }`, which additionally requires the
`Access-Control-Allow-Credentials: true` header and a specific origin
rather than `*`.

## Deployment as a war archive

The embedded `Server` and `TomcatServer` are ready for SSE out of the box.
When deploying as a war archive, the two connection modes have different
requirements:

* **Element-controlled streaming** (`c.sse()`) works without any additional
  configuration. It keeps the request thread for the duration of the stream,
  so on a servlet container that uses a traditional thread-per-request model,
  a large number of concurrent streams can exhaust the request thread pool.
  On Java 21 and later this is best addressed by configuring the container to
  use virtual threads for request handling. The embedded server does this
  automatically.
* **Detached broadcaster mode** (`c.sse(broadcaster)`) uses asynchronous
  request processing, which the servlet specification disables by default.
  The RIFE2 filter, and any other filters and the servlet in the request's
  chain, therefore have to declare that they support it. When RIFE2 is
  declared in `web.xml`:

```xml
<filter>
    <filter-name>RIFE2</filter-name>
    <filter-class>rife.servlet.RifeFilter</filter-class>
    <init-param>
        <param-name>rifeSiteClass</param-name>
        <param-value>com.example.MySite</param-value>
    </init-param>
    <async-supported>true</async-supported>
</filter>
```

If asynchronous support is missing, establishing a broadcaster connection
fails immediately with an `SseAsyncUnsupportedException` whose
message explains how to resolve it.

In a war deployment the container configuration also owns the connection
timeout that bounds writes to clients that stopped reading: Jetty's
connector `idleTimeout` (30 seconds unless configured) and Tomcat's
connector `connectionTimeout` (60 seconds unless configured, and the
`server.xml` that ships with standalone Tomcat sets 20 seconds).
Configure it to be longer than the heartbeat interval, so that stalled
clients are reaped while healthy idle streams stay alive.

## Out-of-container testing

Like the rest of the web engine, event streams can be tested without a
servlet container or a running server. The
[out-of-container testing API](Out-of-container-Testing) parses SSE
responses into typed events:

```java
@Test void verifyEvents() {
    var m = new MockConversation(new TickerSite());
    var events = m.doRequest("/events").getEvents();

    assertEquals("tick", events.get(0).getName());
}
```

Detached broadcasts can be tested synchronously, since the mock response
keeps accumulating whatever is broadcast after the request returns:

```java
@Test void verifyBroadcast() {
    var site = new NewsSite();
    var m = new MockConversation(site);
    var response = m.doRequest("/news");

    site.news.send("extra! extra!");

    assertEquals("extra! extra!", response.getEvents().get(0).getData());
}
```

`MockEvent` exposes the name, ID, retry value, data, with multiple
`data:` fields joined by line feeds in the same way browsers join them, and
comment lines, so keep-alive behavior can be asserted as well.

For events whose data came from a template, the mock response also
captures the template instance with the value assignments that were
active at the moment the event was sent. This makes it possible to
assert on the values of streamed fragments without parsing the event
data, the same way `getTemplate()` works for regular
[out-of-container](Out-of-container-Testing) responses:

```java
var events = m.doRequest("/events").getEvents();
assertEquals("ACME", events.get(0).getTemplate().getValue("symbol"));
assertEquals("42.10", events.get(0).getTemplate().getValue("price"));
```

---

*Next learn more about [Out-of-container Testing](Out-of-container-Testing)*
