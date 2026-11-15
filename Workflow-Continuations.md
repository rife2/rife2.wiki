RIFE2 provides a novel and experimental workflow engine that is based on
RIFE2's continuations engine.

## What's a workflow engine?

A workflow engine allows you to create units of work that always have to execute
when certain events occur. This can decouple general business logic from
specific application logic.

For instance:

* When someone creates a payment (`PAYMENT` event)
  * Trigger a notification
  * Wait for confirmation
* When a notification is triggered (`NOTIFICATION` event)
  * Send an email
* When confirmation arrives (`CONFIRMATION` event)
  * Process the payment

Now from your application logic, all you need to worry about is to trigger the
events with the associated data at the appropriate times. The workflow engine
will then execute the work based on how it has been set up. The work and
their relationships can change over time, but the application logic can still
continue to trigger those events without having to worry about the details of
the general business logic.

## RIFE2's workflow engine

RIFE2's workflow engine is different from others in that when work waits for
events, continuations are used to capture the work state, pause the execution
and completely shut down the running thread. No CPU cycles are being used
anymore. Only when events are triggered later, RIFE2 will look up the
continuation of the work that is waiting, restore the execution and state
exactly where it left off and run it inside a new thread.

Paused work doesn't expire, it will wait for its event for as long as the
workflow exists. The default executor of a workflow uses daemon threads, so
that it doesn't keep the JVM running by itself. When you use a workflow outside
of a web application, you'll need to keep your application running for as long
as the work needs to be available.

> **NOTE:** as of RIFE2 v1.11, paused work doesn't expire and the default
> executor uses daemon threads.

> **NOTE:** the RIFE2 agent needs to be active for the workflow engine to work,
> you can find instructions in the [continuations section](Continuations).
> If the agent is missing, work that pauses for events will fail with an
> error that explains how to resolve it, reported through the
> [error handling](Work-Coordination#handling-work-errors) of the workflow.

> **WARNING:** RIFE2's workflow engine is in a beta stage. The features and
> API have settled, but they might still evolve based on real world usage.
> I'll avoid breaking changes where possible, but can't fully exclude them
> yet in future versions of RIFE2.

## Work example

Let's implement the example at the beginning of this section.

First, we'll define the event types that our workflow can use:

```java
enum WorkType {
    NOTIFICATION, PAYMENT, CONFIRMATION
}
```

Next, let's implement the notification work:

```java
public class NotificationWork implements Work {
    public void execute(Workflow workflow) {
        while (true) {                               // always wait for the next event
            var event = pauseForEvent(NOTIFICATION); // create a continuations and wait for the NOTIFICATION event
            // <--
            // this is where the work will resume when the event triggers,
            // restoring the continuation, along with its state
            // none of the logic above this point will be executed when the
            // continuation resumes
            
            // for this example we're just printing to standard output instead
            // of sending the real email
            System.out.println("Sending notification email " + event.getData());
        }
    }
}
```

The payment work is similar but adds the creation of the confirmation work and
triggers one notification that should be sent:

```java
public class PaymentWork implements Work {
    public void execute(Workflow workflow) {
        while (true) {
            var event = pauseForEvent(PAYMENT);

            System.out.println("Waiting for confirmation " + event.getData());
            workflow.start(new ConfirmationWork(event.getData())); // confirmation work will now wait for its event and already knows the payment data
            workflow.trigger(NOTIFICATION, event.getData());       // trigger a NOTIFICATION event with the data of the payment
        }
    }
}
```

Finally, the confirmation work:

```java
public class ConfirmationWork implements Work {
    private final Object expectedAccount_;
    public ConfirmationWork(Object account) {                   // store the payment data that needs to be confirmed
        expectedAccount_ = account;
    }
    public void execute(Workflow workflow) {
        Event event;
        do {
            event = pauseForEvent(CONFIRMATION);                // wait for a CONFIRMATION event
        } while (event.getData() == null ||                     // continue waiting for confirmation until
                 !event.getData().equals(expectedAccount_));    // the event data matches the payment account

        // for this example we're just printing to standard output instead
        // of sending the real payment
        System.out.println("Sending payment " + event.getData());
    }
}
```

Now that the business logic has been created, we can hook the work up in the
workflow engine and trigger it from the web engine.

---

*Next learn more about [Work Coordination](Work-Coordination)*