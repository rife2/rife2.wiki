When something has to happen while a
[generated administration](CRUD-Administration) adds, updates or deletes
instances, do it in a hook of `CrudEntityOptions`. The hooks receive the
context of the request, and they can refuse an operation with a message that
the user gets to read:

```java
group("/admin", new CrudAdmin(datasource)
    .entity(Article.class, e -> e
        .beforeAdd((c, article) -> article.isSpam() ? "This looks like spam." : null)
        .afterDelete((c, article) -> audit.deleted(c, article))));
```

These are the hooks:

* `prepare`, for additions and updates.
* `beforeAdd`, `afterAdd` and `afterAddCommit`.
* `beforeUpdate`, `afterUpdate` and `afterUpdateCommit`.
* `beforeDelete`, `afterDelete` and `afterDeleteCommit`.
* `beforeMove` and `afterMove`.

You can register each one several times, and they run in the order you
registered them, where the first refusal wins.

> **NOTE:** the CRUD administration and its hooks are available as of RIFE2 v1.11.

## Preparing an instance

`prepare` runs after the form of an addition or an update has been read into
the instance, and before the instance is validated. That's where values go
that you work out from what was entered, like tidied tags or the text that a
search looks through:

```java
.prepare((c, model) -> {
    model.setTags(tidy(model.getTags()));
    model.setSearchText(Stream.of(model.getName(), model.getSummary(), model.getTags())
        .filter(Objects::nonNull).collect(Collectors.joining(" ")));
})
```

What the hook sets is validated with the rest and stored in the same save. When
the validation refuses the instance, the form shows what was entered again,
with the errors. The hook runs before the validation, so any value it reads
can be `null` or empty, even one that's `notNull` or `notEmpty`, for instance
when the field was emptied in the form. A hook that fails on such a value shows
an error page instead of the form with its errors, which is why the example
above leaves `null` values out of the search text, and why `tidy` has to
accept `null`. Like a before hook, it can redirect.

On an addition, the hook runs before the transaction, and the identifier of
the instance is `-1`, so the hook can tell an addition from an update:

```java
.prepare((c, model) -> {
    if (model.getId() < 0) model.setCreated(new Date());
    model.setUpdated(new Date());
})
```

For an update, the hook runs inside the transaction while the row or the list
is held, so keep it short. The instance holds what was submitted for the fields
of the form and what is stored for the other properties. The hook can't change
its identifier, and changing its place makes the update fail.

## Before hooks

A before hook runs once the submission has been validated, and returns `null`
to let the operation go ahead, or the message that refuses it. A refused
addition or edit shows its form again with that message, and a refused
deletion or move goes back to the list with it. Nothing has been stored yet at
that point, so there's nothing to undo.

A before hook decides whether the operation happens, but it shouldn't change
the instance. The instance has already been validated and isn't validated
again, so a value that a before hook sets would be stored without being
checked. Values that you work out belong in `prepare`.

A before hook also shouldn't store anything, since what it writes isn't
reliably taken back when the operation is. Whether the transaction of the
operation is already open depends on the operation and on whether the entity is ordered:

* `beforeUpdate` always runs inside the transaction, on an instance that holds
  what was submitted for the fields of the form and what is stored right then
  for the other properties.
* `beforeDelete` always runs inside the transaction, on the row as it's read
  once the deletion holds it, or holds the list of an ordered entity. That
  includes a change that finished while the deletion waited, and `afterDelete`
  receives the same row.
* `beforeAdd` runs inside the transaction on an ordered entity, after its list
  is held, and before the transaction starts on an entity without an order.

## After hooks

An after hook runs inside the transaction of the operation, once the instance
has been stored or removed and the administration has checked what it can of
what reached the database, see [The identifier and the place of an instance](#the-identifier-and-the-place-of-an-instance).
Throwing from an after hook takes the whole operation back, so anything that
you store belongs here. The query manager's own callbacks run before those
checks, so they can't be used for this.

An after hook can't redirect or answer the request itself, since that would
commit the transaction before the operation is finished. Doing so throws a
`HookDivertedRequestException` and takes the operation back. A before hook can
do either.

## After commit hooks

The transaction can still be taken back after an after hook has run, so work
outside the database that can't be undone, like removing the file of an
instance that was deleted, goes in an after commit hook instead. `afterAddCommit`,
`afterUpdateCommit` and `afterDeleteCommit` run once the transaction of the
operation has committed:

```java
.afterDeleteCommit((c, model) -> packages.remove(model.getPackageFile()))
```

Nothing can be taken back at that point, so a hook that throws is logged, the
hooks after it still run, and the user is told that the operation succeeded but
that the work after it failed. A hook that redirects ends the request there, so
the hooks after it don't run and no message is shown. A deletion's hooks receive the row as it was
deleted, like `afterDelete`. Moves and custom actions don't have after commit
hooks.

## When a hook fails

A hook that throws, apart from an after commit hook, is reported with a
`HookFailedException` that names it, so
an audit hook that breaks a constraint of its own table isn't mistaken for a
problem with the values that the user submitted. When the database refuses a
statement of the hook to break a deadlock, the user is asked to try again, like
for a deadlock of the operation itself.

## When the hooks run

The hooks only run for operations that go through the administration. Your own
code that stores the same beans doesn't run them, so they're the right place
for things that belong to the administration, like recording who changed what,
which the context of the request tells you.

## Keep hooks short

Every other operation on the list waits while a hook of an ordered entity runs, and an operation
that has waited 30 seconds for its list fails with an error. On an entity
without an order, an update or a deletion holds its row while its hooks run,
and some databases make other requests wait for that row, even a browse of
the table.

A hook that writes the row through another connection, like a second
`Datasource` for the same database or another thread, waits for the operation
that runs it. Some databases end that wait with an error after a while, others
keep waiting, and on some of them, even reading the row that way waits. Store
what a hook writes through the datasource of the administration, on the thread
of the request.

## The identifier and the place of an instance

The administration identifies and places every instance through three values:

* the identifier, which says which row an operation is about
* the ordinal, which says where an instance sits in its list
* the property that the ordinal is restricted to, which names that list

Neither a hook nor a callback of the bean may change them. The administration
can't always undo such a change. By the time an `afterInsert` or `afterUpdate`
callback has run, listeners have been told that the operation succeeded, and
work done outside of the database can't be rolled back. Where it costs nothing, the administration checks, and the transaction takes the change back:

* After the hooks have run, it reads back where the instance is, and throws a
  `PlacementChangedException` when an after hook stored it in another list.
* On an ordered entity, an addition and an edit read back where the row was
  stored, with a plain query that doesn't run the callbacks, and throw a
  `PlacementChangedException` when it isn't where it should be.
* An edit checks which row the update wrote, and throws a
  `CallbackChangedIdentifierException` when it's another one.

An addition to an entity without an order and a deletion aren't read back, and
the pages that list instances trust the beans they get.

## Custom actions and ordered entities

A custom action has no hooks, so its work goes in its handler.

On an ordered entity, the handler runs inside a transaction while the list of
the instance is held. The instance is read once that list is held, and
`visibleWhen` is checked again then, so the handler receives the instance with
any move that finished in the meantime, and storing it back with `save` keeps
it where that move put it. Throwing from the handler takes back what it did,
while a handler that writes its own response with `respond()` keeps it.

On an entity without an order, the row of the instance is held instead, and the
handler runs inside its own transaction, which an exception takes back
the same way. Like in a hook, store the instance through the
datasource of the administration.

## Reordering

A move works with where a row sits, so the administration names the row by its
identifier throughout a move, and the move hooks receive that identifier and
the direction instead of the instance:

```java
.entity(Article.class, e -> e
    .movable((c, article) -> !article.isPinned())
    .beforeMove((c, id, upwards) -> archiving ? "The list is being archived, try again later." : null)
    .afterMove((c, id, upwards) -> audit.moved(c, id, upwards)))
```

A move exchanges the row with its neighbour, which `beforeMove` isn't given. To
keep an instance in its place, use the `movable` condition, which is checked
for both rows and hides the buttons that would move either of them. Restore
the instance in `beforeMove` when the decision needs more than its identifier.

`afterMove` runs while the list is still held, so throwing from it takes the
move back. An instance that is already at the end of its list isn't moved, and
then `afterMove` doesn't run.

## The bean's own callbacks

A bean that implements `Callbacks` or `CallbacksProvider` keeps working as
always. Its callbacks run for every restore, insert, update and delete, whether
the administration performs it or your own code does. The administration can't
turn them off, so use the hooks for what belongs to the administration, and
keep the callbacks for what belongs to the bean.

When an administered bean does implement them, they mustn't change
[the identifier or the place of an instance](#the-identifier-and-the-place-of-an-instance),
and a few more rules apply.

### afterRestore has to return true

Returning `false` from `afterRestore` doesn't leave out the instance. It stops
the fetch after that instance, so a list would show the refused row, hide
every row after it, and say the refused row is missing when you click it. As
long as the generic query manager works like this, `afterRestore` has to
return `true` for an administered bean.

There's also no way yet to leave individual instances out of an
administration. A `deletable` condition only decides whether an instance can
be deleted, and a `role` only decides who reaches an entity at all, so neither
of them hides a row. Keep the instances that not everybody may see in a
separate entity.

### Refusals and retries

The `beforeInsert`, `beforeUpdate` and `beforeDelete` callbacks can return
`false` to refuse an operation, which is reported as the instance not having
been added, updated or deleted. They can't say why, which the before hooks
can.

The administration never retries, since the callbacks and the hooks can do
work elsewhere that a retry would repeat, so a submission runs them at most
once.
When the database refuses a deadlocked transaction, or when two applications
that share a database give their first additions to a list the same ordinal at
the same moment, the user is asked to submit again, and the callbacks and
hooks only run again when they do.
