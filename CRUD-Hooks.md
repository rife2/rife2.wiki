When you want something of your own to happen while a
[generated administration](CRUD-Administration) adds, updates or deletes
instances, give it to the hooks of `CrudEntityOptions`.
They exist for exactly that, they receive the context of the request that
caused the operation, and they can refuse an operation with a message that
the user actually gets to read:

```java
group("/admin", new CrudAdmin(datasource)
    .entity(Article.class, e -> e
        .beforeAdd((c, article) -> article.isSpam() ? "This looks like spam." : null)
        .afterDelete((c, article) -> audit.deleted(c, article))));
```

There are eight of them: `beforeAdd`, `afterAdd`, `beforeUpdate`,
`afterUpdate`, `beforeDelete`, `afterDelete`, `beforeMove` and
`afterMove`. Each can be registered several times and they run in the order
they were registered, where the first refusal wins.

> **NOTE:** the CRUD administration and its hooks are available as of RIFE2 v1.11.

## What the hooks guarantee

A before hook runs after the submission has been validated and returns
either `null` to let the operation proceed, or the message that refuses it.
A refused add or edit shows its form again with that message, a refused
deletion or move returns to the list with it. The instance hasn't been
stored yet when a before hook runs, so there's nothing to undo.

An after hook runs inside the transaction of the operation, after the
instance was stored or removed and after the administration has verified
what it's able to verify of what reached the database (see
[The bean's own callbacks](#the-beans-own-callbacks)). Throwing from an after hook therefore
takes the whole operation back. That ordering is the reason these hooks
exist: it can't be had with the query manager's own callbacks, which run
before that verification.

An after hook can't send the request somewhere else. A redirect would commit
the transaction and send the browser on without the operation reporting its
own outcome or verifying what reached the database, so it's refused and
reported as a `HookDivertedRequestException`, which takes the operation
back. A before hook runs
before anything is stored and can divert the request freely.

A hook that fails is reported as that hook having failed, with a
`HookFailedException` naming it. The exception to that is a statement of the
hook that the database refused to break a deadlock, which is reported like
a deadlock of the operation itself, as something to try again. An audit hook that breaks a constraint of
its own table is therefore never mistaken for the administration's own
insert being refused, which would blame the values that the user submitted.

The hooks only run for operations that come through the administration.
Code that stores the same beans directly doesn't trigger them, which is
what makes them the right place for things like recording who changed what,
since the request context tells you exactly that.

## The before hooks decide, the after hooks do

A before hook answers a question, it doesn't change the answer. The
instance it receives has already been validated and isn't validated again
afterwards, so a value that a before hook puts on it is stored without
anything having checked it. Values that an instance should be corrected
with belong in the constraints or in the callbacks of the bean.

Storing something of your own belongs in an after hook for the same reason.
Whether the transaction of the operation is already open when a before hook
runs depends on the operation and the entity. An update always runs
`beforeUpdate` inside its transaction, on an instance that holds what was
submitted for the fields of the form and what is stored right then for
everything else. A deletion always runs `beforeDelete` inside its transaction,
on the row as it's read once the transaction holds that row, or the list of
an ordered entity, so it includes a change that finished while the
deletion waited, and `afterDelete` receives that same row. An ordered entity
holds its list before `beforeAdd` runs, while an unordered one runs it before
its transaction starts. So what a before hook writes isn't reliably taken back
when the operation is. The after hooks run inside that transaction,
always.

Long work doesn't belong in either of them. The whole list waits while a hook
of an ordered operation runs, and an operation that has waited 30 seconds for
its list fails with an error. On an entity that isn't ordered, an update or a
deletion holds its row while its hooks run, which some databases make other
requests wait for, like a browse of the table.

A hook that writes the row through another connection, such as a second
`Datasource` for the same database or another thread, waits for the operation
that runs it. Some databases end that wait with an error after a while, others
keep waiting, and on some of them even reading the row that way waits. Store what it writes
through the datasource of the administration, on the thread of the request.

## The three values

The identifier, the ordinal and the property that the ordinal is restricted
to aren't a hook's to change, exactly like they aren't a callback's to
change. An after hook that stores the instance again and lands it in
another list than the one being held is noticed, since the placement is
read back once more after the hooks have run, and the operation is taken
back with a `PlacementChangedException`. The ordinals of the list it went
to were never locked for it.

## Custom actions and ordered entities

A custom action has no hooks of its own, its handler is where its work goes.

On an ordered entity the handler runs while the list that the instance sits
in is held, inside a transaction. The instance is read once that list is held,
and `visibleWhen` is checked again at that point, so a move that finished in
the meantime is part of what the handler receives. Storing the whole instance
back with `save` therefore keeps where the move put it. Throwing from the
handler takes back what it did, while a handler that responds on its own with
`respond()` keeps it.

On an entity that isn't ordered, the row of the instance is held instead,
while the handler runs inside a transaction of its own, which an exception
takes back the same way. The handler then stores the instance through the
datasource of the administration, like a hook does.
A handler refuses the action by throwing an `ActionRefusedException`, whose
message is shown as a warning.

## Reordering

Moves are the one operation that doesn't hand instances around. The
administration names a row by its identifier throughout a move, since where
the row sits is what a move works with. Their hooks are given that identifier
and the direction:

```java
.entity(Article.class, e -> e
    .movable((c, article) -> !article.isPinned())
    .beforeMove((c, id, upwards) -> archiving ? "The list is being archived, try again later." : null)
    .afterMove((c, id, upwards) -> audit.moved(c, id, upwards)))
```

A move exchanges the row with its neighbour, which `beforeMove` isn't given.
To keep an instance where it is, use the `movable` condition, which is
checked for both rows and hides the buttons that would move either of them.

Restore the instance in the hook when the decision needs more than the
identifier. An `afterMove` hook runs while the list is still held, so
throwing from it takes the move back, and an instance that was already at
the end of its list isn't moved and doesn't run it.

## The bean's own callbacks

A bean that implements `Callbacks` or `CallbacksProvider` keeps behaving
the way it always does: those callbacks run for every restore, insert,
update and delete, whether the administration performs it or your own code
does. The administration can't turn them off, so prefer the hooks above for
everything that belongs to the admin, and keep the bean's callbacks for
what genuinely belongs to the bean.

When a bean under administration does implement them, a few rules apply.

### Three values aren't theirs to change

The administration identifies and places every instance through three
values:

* the identifier, which says which row an operation is about
* the ordinal, which says where an instance sits
* the property that the ordinal is restricted to, which names the list
  that it sits in

A callback that changes one of these makes an instance describe a different
row than the one that a request asked for, or moves it out of the list
whose ordinals were locked for it. That's something the administration
relies on not happening, rather than something it can undo: by the time an
`afterInsert` or `afterUpdate` callback has run, listeners have already
been told that the operation succeeded, and work that a callback performed
outside of the database can't be rolled back.

Where noticing costs nothing, it's noticed. On an ordered entity, add and
edit read back where the row was stored with a plain query on the table,
deliberately bypassing the callbacks themselves, and throw a
`PlacementChangedException` when it isn't where it was asked to go. An edit
also checks which row the update wrote, and throws a
`CallbackChangedIdentifierException` when it's another one. Either way the
transaction takes the database change back. An unordered addition and a
deletion aren't read back. The pages that list instances trust the beans they're handed,
since verifying every row of every page would cost a query for each of
them.

### afterRestore has to return true

Returning `false` from `afterRestore` doesn't leave out the instance it
was given. The bean fetcher collects the instance before it consults the
callback's result, and a `false` return stops the fetch, so a listing would
show the row that was refused while hiding every row behind it, and
clicking that row would report it missing. Until those semantics change in
the generic query manager, `afterRestore` under an administration has to
return `true`.

There is also no way yet to leave individual instances out of an
administration. A `deletable` condition only decides whether an instance
can be deleted, and a `role` only decides who reaches an entity at all.
Neither hides a row. Keep the instances that not everybody may see in an
entity of their own.

### Refusals and retries

The `beforeInsert`, `beforeUpdate` and `beforeDelete` callbacks may return
`false` to refuse an operation, which is reported as the instance not
having been added, updated or deleted. They can't say why, which is what
the before hooks above do better.

A single submission runs callbacks and hooks at most once. The
administration doesn't retry operations, precisely because they're allowed
to do work elsewhere and a retry would repeat it. The one collision it
can't prevent, two applications sharing a database that each hand their
very first addition to a list the same ordinal, is refused by the unique
constraint on the ordinal and reported back on the form as something to
submit again, so the repeat is an explicit user action
rather than a hidden loop. Within one application even that doesn't happen,
since the operations of a list wait for each other there as well.

The same goes for a transaction that the database refuses to break a
deadlock: the operation is reported as something to try again, and the
callbacks and hooks only run again when somebody does.
