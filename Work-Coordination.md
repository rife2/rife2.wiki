With the work units that were defined in the [previous section](Workflow-Continuations)
we can create a workflow that coordinates the work.

## Setting up the workflow

We can for instance integrate the workflow into a RIFE2 [site](Site) and 
start the `NotificationWork` and `PaymentWork` units during setup. These will
then be ready to receive triggered events.

For instance:

```java
public class HelloWorkflow extends Site {
    enum WorkType {
        NOTIFICATION, PAYMENT, CONFIRMATION
    }

    final Workflow workflow = createWorkflow();

    // ... NotificationWork, PaymentWork and ConfirmationWork classes ...
    
    public void setup() {
        workflow.start(new NotificationWork());
        workflow.start(new PaymentWork());

        // ... routes ...
    }

    public static void main(String[] args) {
        new Server().start(new HelloWorkflow());
    }
}
```
> **NOTE:** when integrating workflows with the web engine, it's recommended
> to use the `Site`'s `createWorkflow()` method in order to properly slot the
> workflow into the [hierarchical properties](Hierarchical-Properties). When
> running standalone, you can use `new Workflow()` to create a new
> instance.

## Send events from elements

As a final step in our example, we're creating three routes and three elements
that will directly send events.

For instance:

```java
public class HelloWorkflow extends Site {
    // ...    
    public void setup() {
        // ... workflow setup

        get("/notification", c -> workflow.trigger(NOTIFICATION, c.parameter("account")));
        get("/payment", c -> workflow.trigger(PAYMENT, c.parameter("account")));
        get("/confirm", c -> workflow.inform(CONFIRMATION, c.parameter("account")));
    }
    // ... main
}
```

You'll notice that there are two ways to send events:

```java
workflow.trigger(Object type, Object data); // Sends event that will be queued if nobody is waiting
workflow.inform(Object type, Object data);  // Sends event that will be lost if nobody is waiting
```

The distinction between `trigger` and `inform` matters. For instance, consider
the `CONFIRMATION` event, if we would use `trigger` here, any confirmation sent
before the `PAYMENT` event is triggered, will be added to a queue. As soon as
the `PaymentWork` class calls `workflow.start(new ConfirmationWork(event.getData()));`,
a `ConfirmationWork` instance will pause for the `CONFIRMATION` event and find
one in the queue, resuming immediately. When using `inform`, that earlier
confirmation will not be queued but be discarded instead. `ConfirmationWork`
will then not resume immediately but pause until the confirmation comes through
afterwards.

Events are delivered to the registered listeners before the work that's
paused for them is resumed. This means that the events that work triggers
after it woke up will always reach the listeners after the event that woke
it up. Note that there's no guaranteed order for events that are triggered
at the same time from independent threads.

## Test the example

In our example, each element will send a dedicated event with the value of the
`account` query string parameter.

For instance when you type this in your console 
```console
curl "http://localhost:8080/notification?account=test"
```

The application will print:
```
Sending notification email test
```

Typing this:
```console
curl "http://localhost:8080/payment?account=test"
```

Will print:
```
Waiting for confirmation test
Sending notification email test
```

And finally typing this:
```console
curl "http://localhost:8080/confirm?account=test"
```

Will print:
```
Sending payment test
```

You can find the [full example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloWorkflow.java)
in the RIFE2 GitHub repository.

## Handling work errors

When work throws an exception, the workflow considers it to be finished,
so `waitForNoWork()` and `waitForPausedWork()` will return normally. The
failures are logged to the `rife.workflow` logger, unless you register your
own error listeners:

```java
workflow.addErrorListener(error -> {
    // error is a WorkErrorException, its message describes which work
    // failed and getCause() holds the original exception
});
```

Error listeners are called on the thread that was executing the work, and
as soon as you register one, the default logging won't happen anymore.
This is how you detect failures when you coordinate work, since after
`waitForNoWork()` returns, your error listener will have received an error
for every work instance that didn't complete successfully.

`waitForPausedWork()` returns a boolean, so that you can tell why it
returned. It's `true` when work is actually paused for events, and `false`
when there's no active work left that could still pause, for instance
because all the work has finished or failed:

```java
workflow.start(new PaymentWork());
if (workflow.waitForPausedWork()) {
    workflow.trigger(PAYMENT, account);
}
```

> **NOTE:** a common cause of work failure is missing continuations
> instrumentation, for instance when the RIFE2 agent isn't active. The
> workflow engine detects this situation and reports it with instructions
> in the error message.

> **TIP:** workflow events can also be sent to browsers as
> [server-sent events](Server-Sent-Events#broadcasting-workflow-events)
> by registering an `SseWorkflowBridge` as a workflow listener.

---

*Next learn more about [Config](Config)*
