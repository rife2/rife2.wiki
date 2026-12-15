It's very common for web applications to have background tasks that need to run
with a certain frequency. Often these are deployed as separate scripts that
are triggered by cron on a Linux system. RIFE2 provides a pure Java approach
where tasks can be stored in a database and be scheduled for execution at
certain intervals.

## Install the scheduling structure

To obtain an instance of the scheduler for a particular database, all you need
to do is to get an instance from the `DatabaseSchedulingFactory`. Before the
first use, you should make sure the database structure is created with the
`install()` method.

For instance:

```java
var scheduling = DatabaseSchedulingFactory.instance(datasource);
scheduling.install();
```

> **NOTE:** RIFE2 also provides a `MemoryScheduling` that isn't backed by a
> database. It doesn't require installation, but it will also not persist
> tasks across restarts.

## Create an executor and tasks

The RIFE2 scheduler has two basic components: executors and tasks. An `Executor`
contains the Java logic that will be executed by the scheduler, and a `Task`
contains the frequency at which the executor needs to run. In other words,
an `Executor` specifies what to do and a `Task` specifies when to do it.
Each executor can have many different tasks, and each task can contain
taskoptions that optionally provide additional information.

Let's create a simple executor that counts how many times a task was executed
for it.

```java
public class CounterExecutor extends Executor {
    private int counter_ = 0;

    public boolean executeTask(Task task) {
        counter_ += 1;
        return true;
    }

    public int getCount() {
        return counter_;
    }
}
```

The `executeTask(Task)` method is the only one that the executor has to
implement, it receives an instance of each task that needs to be executed and
returns whether the execution was successful or not. If the task execution was
not successful, then the scheduler automatically reschedules it so that it
can be tried again. The re-schedule delay is by default 1 second, but by
overriding the `getRescheduleDelay` method, each executor can change this.
The task is tried again at the first check of the scheduler after that delay.

> **NOTE:** failed tasks are tried again as of RIFE2 v1.11.

Now, let's register the executor with a scheduler:

```java
var scheduler = scheduling.createScheduler();
var executor = new CounterExecutor();
scheduler.addExecutor(executor);
```

Next, we can start creating and adding tasks. Each executor has a task type
identifier, which defaults to the fully qualified class name of your executor
class. If you want to use another task type identifier, you can override the 
`getHandledTaskType()` method.

To create a new task for an executor with the right task type, you can call
the executor's `createTask()` method, then customize the task and add it to the
scheduler.

For instance:

```java
scheduler.addTask(executor.createTask()
    .frequency(Frequency.MINUTELY));
```

> **NOTE:** tasks can either be scheduled repeatedly with a frequency like
> above, or a specific timestamp can be set to execute a task as a one-shot in 
> the future using `.planned(long timestamp)`.

Now, make sure to start the scheduler and this task will run every minute,
causing the executor to increase its counter. If you add multiple tasks, the
counter will increase more rapidly.

```java
scheduler.start();
```

The scheduler checks for tasks to execute every 30 seconds, which you can
change with `scheduler.setSleepTime(int)` in milliseconds. A task runs at
the first check after its planned time.

> **NOTE:** planned times are kept to the millisecond as of RIFE2 v1.11.

When the database is unavailable or busy at a check, the scheduler logs a
warning, skips that check and tries again at the next one. A task that ended
during that time is marked as done or rescheduled at the first check after the
database works again, so it isn't left marked as running, as long as the
scheduler keeps running. Any other error stops the
scheduler.

> **NOTE:** the scheduler goes on after a database error as of RIFE2 v1.11.

## Specifying the task frequency

The `Frequency` class supports cron-like frequency specifications. The format
is 5 fields separated by a space:

```
* * * * *
```

The format of the fields, from left to right is:
```
field         allowed values
-----         --------------
minute        0-59
hour          0-23
day of month  1-31
month         1-12
day of week   1-7 (7 is Sun)
```

Please refer to the standard `crontab` manual for more details. To make your
life easier, RIFE2 provides a DSL to create the frequency specification and
even has a number of predefined ones that you can use right off the bat.

For instance:

```java
Frequency.MINUTELY  // every minute
Frequency.HOURLY    // every hour at first minute
Frequency.DAILY     // every day at midnight
Frequency.MONDAYS   // every monday at midnight
Frequency.TUESDAYS  // every tuesday at midnight
// ...
Frequency.MONTHLY   // every first day of the month at midnight
// ...
```

The DSL aims to be very intuitive and provides constructs like shown below,
which will execute the task every Friday in January and July at half past noon
and half past midnight:

```java
new Frequency()
    .atHours(0, 12)
    .atMinute(30)
    .on(DayOfWeek.FRIDAY)
    .in(Month.JANUARY, Month.JULY)
```

Please refer to the `Frequency` javadoc for more details.

## Creating task options

Sometimes you want to have different configurations for each task execution,
even though the same executor is used. You could for instance change the email
address that status emails are being sent out to based on when they are
generated.

Let's change our example to allow each task to specify the increment
at which the counter should be updated:

```java
var task = executor.createTask().frequency(Frequency.MINUTELY);
scheduler.addTask(task); // make sure to add the task before creating the option
                         // otherwise they will not be linked together
    
var option = task.createTaskOption().name("increment").value("2");
scheduler.addTaskOption(option);
```

Now we can change the `Executor` to use that `increment` option:

```java
public static class CounterExecutor extends Executor {
    // ...
    public boolean executeTask(Task task) {
        counter_ += Integer.parseInt(task.getTaskOptionValue("increment"));
        return true;
    }
    // ...
}
```

---

*Next learn more about [Resource Abstraction](Resource-Abstraction)*