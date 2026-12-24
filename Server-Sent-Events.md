Server-sent events (SSE) let your web application push live updates to
browsers over a plain HTTP connection. These can be progress reports,
notifications, tickers, dashboards, or HTML fragments that update parts of
a page as things happen on the server.

SSE support is part of RIFE2's web engine and doesn't require any
additional dependencies. An event stream is a regular route, so you can
use type-safe URL generation, authentication, sessions, filtered template
tags, and out-of-container testing with it, like with any other route.
RIFE2 takes care of the details of the protocol for you, like the response
headers, disabling buffering and compression, flushing each event right
away, sending data that has several lines as several `data:` lines, and
supporting reconnections.

> **NOTE:** server-sent events are available as of RIFE2 v1.10.

## Streaming from an element

When you call `sse()` on the element context, the response turns into an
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

RIFE2's embedded Jetty server automatically uses virtual threads on Java 21
and later, so each open event stream will occupy a virtual thread instead of a
platform thread, and this blocking style won't limit how many streams can
be open at the same time.

When the client disconnects, the next `send()` will fail, `isOpen()`
becomes `false`, and your element returns.

## Building events

You build events fluently with `ServerSentEvent`. All the fields are
optional and they're only sent when you set them:

```java
sse.send(new ServerSentEvent()
    .name("update")       // the event name browsers listen for
    .id("42")             // used by browsers for reconnection
    .retry(5000)          // reconnection delay in milliseconds
    .data("first line\nsecond line"));  // becomes multiple data: fields
```

There are also convenience methods for the common cases:

```java
sse.send("just some data");     // an unnamed data-only event
sse.comment("keep-alive");      // a comment line, invisible to listeners
```

The `id` and `retry` fields control what the browser does when it
reconnects, which is described in
[Reconnection support](#reconnection-support).

## Broadcasting to many clients

When events come from elsewhere in your application, the element doesn't
need to stay in control of the connection. If you pass an `SseBroadcaster`
to `sse()`, the connection is detached from the element. The element will
return immediately while the connection stays open, and you can send
events to all the connected clients from other parts of your application,
like another element, a [scheduler](Scheduler) task, a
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
sending to them fails. When you broadcast a heartbeat comment
periodically, intermediaries won't close idle connections, and the
disconnected ones will be cleaned up:

```java
news.comment("keep-alive");
```

Instead of scheduling this yourself, you can also let the broadcaster send
the comment at a fixed interval on a daemon thread:

```java
news.heartbeat(Duration.ofSeconds(15));
```

`stopHeartbeat()` ends the heartbeat without affecting the connections or
the event history.

Sending an event is a blocking write. A client that stops reading without
disconnecting will stall the sending thread instead of failing the write,
and the heartbeat can't clean up such a connection, since it waits behind
the same stalled write. Only the connection timeout of the servlet
container puts a limit on this, so you should configure it, with the
embedded servers through `Server.connectionIdleTimeout(ms)` or
`TomcatServer.connectionTimeout(ms)`. Keep it longer than the heartbeat
interval, so that healthy idle streams stay alive. The embedded Jetty
server closes connections that are idle for 30 seconds by default and
embedded Tomcat uses 60 seconds, so with the Jetty default a 15 second
heartbeat is appropriate, while a 30 second heartbeat would race the
timeout.

Closing the broadcaster ends all its open connections and stops the
heartbeat:

```java
news.close();
```

A natural place to do this is the `destroy()` method of your router, which
RIFE2 calls when the web application shuts down, both on the top-level site
and on every router that was added with `group()`.

### Targeting connections

You can also send events to only some of the connections by providing a
filter. The filter receives each connection and can look at its context,
which is the context of the request that established the connection, to
decide whether it should receive the event. Together with the
[authentication](Authentication-Sessions) `Identified` element, this makes
it possible to push events to specific users or roles. The identity is read
through the `AuthConfig` of your site, here called `config` like on the
[Protected Routes](Protected-Routes) page:

```java
broadcaster.send(new ServerSentEvent().name("alert").data("admins only"),
    connection -> {
        var identity = config.identityAttribute(connection.context());
        return identity != null && identity.getAttributes().isInRole("admin");
    });
```

Since the context of a connection is the one of the request that
established it, a filter will see the authentication state and the
parameters from the moment that the client connected. A logout also
doesn't automatically end a stream, but you can close the connections
whose context isn't appropriate anymore with the same kind of filter:

```java
broadcaster.close(connection -> {
    var identity = config.identityAttribute(connection.context());
    return identity != null && identity.getLogin().equals(login);
});
```

## JSON events

For clients that consume the stream with JavaScript instead of htmx,
events can also contain JSON data. The `json()` builder method serializes
any value with [RIFE2's JSON support](JSON), and converts beans and
records to JSON objects with their properties:

```java
broadcaster.send(new ServerSentEvent().name("update").json(task));
```

```js
source.addEventListener("update", (event) => {
    const task = JSON.parse(event.data);
});
```

Compact JSON doesn't contain line breaks, so the payload will always be
a single `data` field, whatever the values inside are.

Both event bridges also have a JSON variant of their default conversions.
`SseGqmBridge.json()` sends inserted and updated beans as JSON objects,
and deletions as `{"id": n}`, while `SseWorkflowBridge.json()` sends the
data of workflow events as JSON, with the event type as the SSE event
name:

```java
manager.addListener(SseGqmBridge.json(broadcaster));
workflow.addListener(SseWorkflowBridge.json(broadcaster));
```

In your tests, the out-of-container testing API can parse JSON events
back into typed values with `getDataAsJsonObject()` and `getDataAsBean()`:

```java
var event = m.doRequest("/events").getEvents().get(0);
assertEquals("ACME", event.getDataAsBean(Product.class).getName());
```

You can also maintain JSON payloads as template files, since events work
with templates of any type. A `TemplateFactory.JSON` template goes through
`template()` and `templateBlock()` just like an HTML one, with `setBean()`
filling its values as JSON, and the filtered tags resolved for each
connection that receives it:

```java
var t = TemplateFactory.JSON.get("stock_update");
t.setBean(stock);
broadcaster.send(new ServerSentEvent().name("stock").template(t));
```

## HTML fragments as event data

An event can use a [template](Bidirectional-Templates) as its data with
`template()`. The template will be processed exactly like
`c.print(template)` would do, and all the
[filtered template tags](Filtered-Template-Tags), like `route:`, `auth:`,
`param:` and `cookie:`, are resolved for each connection that receives
it. This means that you can maintain the content of your events as
regular HTML template files:

```java
var t = c.template("stock_row");
t.setValueEncoded("symbol", symbol);
t.setValueEncoded("price", price);
sse.send(new ServerSentEvent().name("stock").template(t));
```

With `templateBlock()`, an event can use the content of a single template
block instead of the whole template. This lets you keep a page and the
event fragments that update it in the same template file. The page renders
a block in place for the initial state, and the event stream renders that
same block again with new values. Both variants also exist as `send()`
methods on the connection and on the broadcaster:

```java
sse.send(t, "stock_row");                                        // one block
sse.send(new ServerSentEvent().name("stock").templateBlock(t, "stock_row"));
```

This works very well together with [htmx](https://htmx.org) and its
[SSE extension](https://htmx.org/extensions/sse/), which swap fragments
that were rendered on the server into the page. The complete
[HelloSse example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSse.java)
implements a live server clock with a single template file:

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

The `HelloSse.html` template contains the page, and the `clock_row` block
that's rendered in place when the page first loads and is streamed as
events afterwards. It connects to the stream with a `route:` tag, so that
the URL is generated from the route definition:

```html
<script src="https://unpkg.com/htmx.org@2.0.4"></script>
<script src="https://unpkg.com/htmx-ext-sse@2.2.3"></script>

<div hx-ext="sse" sse-connect="{{v route:clock/}}" sse-swap="clock">
    <!--v clock_row/-->
</div>
<!--b clock_row--><p>The server time is <strong><!--v time/--></strong></p><!--/b-->
```

When the page first loads, it shows the current server time, and every
second each connected browser replaces the content of the `div` with the
newly rendered block. The first render and every update come from the same
markup, and since the events contain HTML that was rendered on the server,
you don't need any templating on the client.

## Broadcasting database changes

The [generic query manager](Generic-Query-Manager) notifies its listeners
of the data changes that pass through it. The `SseGqmBridge` is such a
listener, which sends every inserted, updated and deleted bean to all the
connected SSE clients:

```java
var products = GenericQueryManagerFactory.instance(datasource, Product.class);
products.addListener(new SseGqmBridge<>(broadcaster));
```

By default, the name of the operation, which is `inserted`, `updated` or
`deleted`, becomes the SSE event name, and the string representation of
the bean, or of the object ID for deletions, becomes the SSE event data.
You can customize the conversion of each operation separately, and since
the query manager works with beans, `setBean()` can directly fill a
template fragment:

```java
products.addListener(new SseGqmBridge<Product>(broadcaster)
    .onInserted(product -> {
        var t = TemplateFactory.HTML.get("catalog");
        t.setBean(product);
        return new ServerSentEvent().name("product").templateBlock(t, "product_row");
    })
    .onDeleted(objectId -> null));  // don't broadcast deletions
```

With this in place, saving a bean anywhere in your application will
update the list in every connected browser. Restoring beans doesn't
broadcast any events, and the bridge only sees the changes that are made
through the query manager that it's registered with. Changes that reach
the database in other ways aren't broadcast.

The bridge is notified after the database operation has completed, so a
failure in the conversion or the broadcast can't affect the result of a
change that already happened. Such failures don't propagate to the
`save()` or `delete()` call, they're logged to the `rife.engine` logger
instead. You can handle them yourself with `onError()`, which replaces
the logging:

```java
products.addListener(new SseGqmBridge<Product>(broadcaster)
    .onError(error -> {
        // handle the conversion or broadcast failure
    }));
```

The error listener is executed on the thread that performed the database
operation. A failure inside the listener can't affect that operation
either, it's logged together with the failure that the listener received.

The
[HelloSseDatabase example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSseDatabase.java)
implements a shared task list where each of the three operations does
something different with htmx. Inserted rows are appended to the list,
updated rows replace themselves through an out-of-band swap, and deleted
rows remove themselves with an out-of-band delete. The example also
versions its schema with declarative `DbMigrations` instead of calling
`install()` directly, and stores the migration state in the same database.

## Broadcasting on a schedule

For periodic broadcasts, you can use the [scheduler](Scheduler) to send
events with cron-like frequencies. Since the executor is the only part of
the scheduler that you need here, the in-memory scheduling doesn't require
any database setup:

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

The frequencies of the scheduler work with minutes. For shorter
intervals, like the clock that ticks every second in the
[HelloSse example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSse.java),
a plain `ScheduledExecutorService` is simpler. The scheduler gives you
cron-like scheduling and, when it's backed by a database, tasks that
survive restarts.

## Broadcasting workflow events

RIFE2's [workflow engine](Workflow-Continuations) coordinates work through
events. The `SseWorkflowBridge` is a workflow listener that sends every
event that's triggered in the workflow to all the connected SSE clients:

```java
workflow.addListener(new SseWorkflowBridge(broadcaster));
```

By default, the string representation of the workflow event type becomes
the SSE event name, and the event data becomes the SSE data. You can
provide your own converter to change this, to render template fragments,
or to leave out events by returning `null`:

```java
workflow.addListener(new SseWorkflowBridge(broadcaster, event -> {
    if (event.getType() != OrderEvents.SHIPPED) return null;
    var t = TemplateFactory.HTML.get("order_shipped");
    t.setValueEncoded("order", event.getData());
    return new ServerSentEvent().name("shipped").template(t);
}));
```

This allows work that's [coordinated through the workflow](Work-Coordination)
to report its progress to browsers while it's executing. The
[HelloSseWorkflow example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSseWorkflow.java)
implements a workflow-driven countdown whose progress is streamed as
template block fragments.

## Reconnection support

Browsers automatically reconnect to SSE streams that get interrupted, and
send along the ID of the last event that they received. When you enable
the event history of a broadcaster, it will replay the missed events to
the clients that reconnect:

```java
final SseBroadcaster news = new SseBroadcaster().history(100);
```

With the history enabled, the broadcaster assigns the SSE ID of every
event that has a name, data or a template, and keeps the last `capacity`
of them, with the template data as it was when the event was broadcast.
The IDs are made up of an epoch that identifies the broadcaster instance
and a sequence number that keeps increasing, so that an ID from before an
application restart can't be mistaken for a position in the sequence of
the new instance. When a client reconnects, the events that were kept
after the last ID that it received are replayed before it rejoins the
live stream. Events that were targeted with a filter are only replayed to
the connections that match the filter, and heartbeat comments are neither
kept nor given IDs.

Event IDs that your application assigns itself and the history of a
broadcaster are two different ways to handle reconnections, which can't
be combined. Sending an event with its own `id()` through a broadcaster
that has a history will throw an `IllegalArgumentException`.

Only the events that are sent through the broadcaster are part of the
history, the events that you send directly to an individual connection
aren't. When multiple threads broadcast at the same time, the order in
which their events reach a connection isn't guaranteed, and such events
can be delivered again after a reconnection. Events that are broadcast
one after the other from a single thread will always arrive in order.

### Closing the initial connection gap

Browsers only send their last event ID when they *re*connect, so the
events that occur between the rendering of a page and the moment its
stream is established would normally be missed. To close that gap, you can
put the ID of the most recently sent event in the stream URL, which will
be honored the same way as the reconnection header:

```java
t.setValue("lastEventId", broadcaster.lastEventId());
```

```html
<body hx-ext="sse" sse-connect="{{v route:events/}}?lastEventId={{v lastEventId/}}">
```

You do need to make sure that no change that broadcasts an event can
happen between reading the ID and rendering the data. An event that's
sent between reading `lastEventId()` and querying the data would otherwise
be part of the rendered page and also be replayed when the stream
connects. The
[HelloSseDatabase example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloSseDatabase.java)
does this with a shared lock around its changes and the rendering of its
page, so that tasks that are saved while a page is loading are replayed
when its stream connects, without appearing twice.

### Sizing and tuning the history

The history should cover the events that can occur during the longest
disconnection that you want to bridge seamlessly. Its capacity is thus the
peak event rate multiplied by that duration, with some safety margin. A
ticker at one event per second needs around 250 to bridge two minutes,
while a task board with a few events per minute covers hours with 100. For
broadcasters that send many events, replaying a long gap can be heavier
for the client than rendering the page again, so a smaller history with a
full page refresh as fallback is often better. When a client reconnects
after missing more events than the history contains, nothing will be
replayed. Your application's initial page render is then the fallback,
which also covers application restarts, since the history is kept in
memory. Reconnections with an ID from before a restart are counted as gaps
in the statistics, like events that were already dropped. Since the
client provides the reconnection ID, each reconnection can ask for up to
`capacity` events to be replayed, so keep the capacity reasonable for
streams that are accessible without authentication.

`historyStats()` tells you how the history is performing, which you can
for instance show on a route during development:

```java
Route stats = get("/sse-stats", c -> c.print(broadcaster.historyStats()));
```

```
capacity: 100, buffered: 100, ids: 1475..1574, replays: 212, gaps: 3, max missed events: 340
```

The two numbers that matter for tuning are `gaps`, which are the
reconnections that couldn't be replayed because the events had already
been dropped, and `max missed events`, which is the largest number of
events that any reconnecting client had missed. A capacity of about twice
that maximum will cover every reconnection that has been seen. Every gap
is also logged to the `rife.engine` logger, with the capacity that would
have covered it.

Since mock broadcasts are synchronous, you can verify the size of your
history with a test, instead of finding out at runtime:

```java
// broadcast 200 events, reconnect from before them, assert no gap
var response = m.doRequest("/events", new MockRequest().header("Last-Event-ID", firstId));
assertEquals(200, response.getEvents().size());
assertEquals(0, broadcaster.historyStats().gaps());
```

For streams that your element controls without a broadcaster,
`sse.lastEventId()` gives you the last ID that the client received, so
that you can replay the events yourself. You can tune the reconnection
delay by sending `retry(milliseconds)` with any event.

## Cross-origin streams

`EventSource` is subject to the same-origin policy. When the stream is on
a different origin than the page, which is common during SPA development
with a separate front-end dev server, the SSE route needs to send CORS
headers. RIFE2 doesn't add those automatically, but you can provide them
for a group of routes with a `before()` element:

```java
before(c -> c.setHeader("Access-Control-Allow-Origin", "https://app.example.com"));
```

Cookies are only sent when the `EventSource` is created with
`{ withCredentials: true }`, which also requires the
`Access-Control-Allow-Credentials: true` header and a specific origin
instead of `*`.

## Deployment as a war archive

The embedded `Server` and `TomcatServer` are ready for SSE out of the box.
When you deploy as a war archive, the two connection modes have different
requirements:

* **Element-controlled streaming** (`c.sse()`) works without any additional
  configuration. It keeps the request thread for as long as the stream is
  open, so on a servlet container that uses a thread for each request, a
  large number of streams can use up all the request threads. On Java 21 and
  later, the best way to address this is to configure the container to use
  virtual threads for requests, which the embedded Jetty server
  does automatically.
* **Detached broadcaster mode** (`c.sse(broadcaster)`) uses asynchronous
  request processing, which the servlet specification disables by default.
  The RIFE2 filter, and any other filters and the servlet that handle the
  request, thus have to declare that they support it. When you declare
  RIFE2 in `web.xml`, that looks like this:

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
will immediately fail with an `SseAsyncUnsupportedException`, whose
message explains how to resolve it.

In a war deployment, the configuration of the container also determines
the connection timeout that limits writes to clients that stopped reading.
For Jetty that's the connector's `idleTimeout`, which is 30 seconds unless
you configure it, and for Tomcat the connector's `connectionTimeout`, which
is 60 seconds unless you configure it, while the `server.xml` that comes
with standalone Tomcat sets it to 20 seconds. Configure it to be longer
than the heartbeat interval, so that stalled clients are cleaned up while
healthy idle streams stay alive.

## Out-of-container testing

Like the rest of the web engine, you can test event streams without a
servlet container or a running server. The
[out-of-container testing API](Out-of-container-Testing) parses SSE
responses into typed events. For an element that sends its events and then
returns:

```java
@Test void verifyEvents() {
    var m = new MockConversation(new Site() {
        public void setup() {
            get("/events", c -> {
                var sse = c.sse();
                sse.send(new ServerSentEvent().name("tick").data("one"));
                sse.send(new ServerSentEvent().name("tick").data("two"));
            });
        }
    });
    var events = m.doRequest("/events").getEvents();

    assertEquals(2, events.size());
    assertEquals("tick", events.get(0).getName());
}
```

You can test detached broadcasts synchronously, since the mock response
keeps collecting whatever is broadcast after the request returned:

```java
@Test void verifyBroadcast() {
    var site = new NewsSite();
    var m = new MockConversation(site);
    var response = m.doRequest("/news");

    site.news.send("extra! extra!");

    assertEquals("extra! extra!", response.getEvents().get(0).getData());
}
```

`MockEvent` gives you the name, the ID, the retry value, the data, with
multiple `data:` fields joined by line feeds in the same way browsers join
them, and the comment lines, so that you can also check the keep-alive
behavior.

For events whose data came from a template, the mock response also keeps
the template instance with the values that were set when the event was
sent. This makes it possible to check the values of streamed fragments
without parsing the event data, the same way `getTemplate()` works for
regular [out-of-container](Out-of-container-Testing) responses:

```java
var events = m.doRequest("/events").getEvents();
assertEquals("ACME", events.get(0).getTemplate().getValue("symbol"));
assertEquals("42.10", events.get(0).getTemplate().getValue("price"));
```

---

*Next learn more about [htmx Support](htmx-Support)*
