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
> running standalone, you can simply use `new Workflow()` to create a new
> instance.

## Trigger events from elements

As a final step in our example, we're creating three routes and three elements
that will directly trigger events.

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

Each element will trigger a dedicated event with the value of the `account`
query string parameter.

For instance when you type this in your console 
```bash
curl "http://localhost:8080/notification?account=test"
```

The application will print:
```
Sending notification email test
```

Typing this:
```bash
curl "http://localhost:8080/payment?account=test"
```

Will print:
```
Waiting for confirmation test
Sending notification email test
```

And finally typing this:
```bash
curl "http://localhost:8080/confirm?account=test"
```

Will print:
```
Sending payment test
```

You can find the [full example](https://github.com/gbevin/rife2/blob/main/app/src/main/java/rife/HelloWorkflow.java)
in the RIFE2 GitHub repository.

---

*Next learn more about [Scheduler](Scheduler)*
