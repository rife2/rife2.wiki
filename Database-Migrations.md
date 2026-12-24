RIFE2 provides declarative database migrations that evolve your schema
through version steps that you register explicitly.

> **NOTE:** database migrations are available as of RIFE2 v1.10.

Nothing is ever discovered or executed behind your back. You register each
migration by hand with a version number, and you decide when the migrations
run. There's no classpath scanning, no automatic execution at startup, and
no diffing.

## Writing a migration

A migration extends `DbMigration` and declares its steps in `up()`. These
steps can be query builders, literal SQL statements, or Java logic:

```java
public class CreateArticles extends DbMigration {
    public void up() {
        add(createTable("articles")
            .column("id", int.class, CreateTable.NOTNULL)
            .column("title", String.class, 150)
            .primaryKey("id"));
        add(createIndex("idx_articles_title").table("articles").column("title"));
    }
}
```

The protected factory methods like `createTable` and `createIndex` create
regular [query builders](Query-Builders) for the datasource that is being
migrated. Creating a builder doesn't add a step though, you always add each
step yourself with `add`.

## Making a migration reversible

A migration that extends `DbMigration` directly is irreversible, and
rolling it back will throw an `IrreversibleMigrationException`. To make a
migration reversible, you extend `ReversibleDbMigration` instead and also
declare the reverse steps in `down()`:

```java
public class CreateArticles extends ReversibleDbMigration {
    public void up() {
        add(createTable("articles")
            .column("id", int.class, CreateTable.NOTNULL)
            .column("title", String.class, 150)
            .primaryKey("id"));
        add(createIndex("idx_articles_title").table("articles").column("title"));
    }

    public void down() {
        add(dropIndex("idx_articles_title").table("articles"));
        add(dropTable("articles"));
    }
}
```

The base class that you pick declares whether a migration is reversible,
so you can see it right in the class declaration.

## Registering and running

You register your migrations on a `DbMigrations` instance with strictly
increasing version numbers, and this list is the complete migration history
of your application:

```java
var state = DatabaseResourcesFactory.instance(datasource);
var migrations = new DbMigrations(datasource)
    .state(state)
    .add(1, new CreateArticles())
    .add(2, new AddPublicationDate());
migrations.migrate();
```

`migrate()` looks at the current version, executes only the migrations
that haven't been applied yet, and records the new version. Running it
again will do nothing until you register a higher version. `rollback()`
reverses the last migration that was applied, and you can also give both
methods an explicit target version.

Each migration executes inside a transaction together with the update of
its version, so when a step fails, the changes of that migration and the
version are rolled back together. Note that not every database can roll
back DDL, so with those a failed migration can leave part of its schema
changes behind.

## Version state

The current version is stored as the content of a resource through the
[resource abstraction](Resource-Abstraction). You can use
`DatabaseResources` to store it in the same database, or
`DirectoryResources` to store it as a plain file:

```java
var migrations = new DbMigrations(datasource)
    .state(new DirectoryResources(new File("data")), "schema/version")
    .add(1, new CreateArticles());
```

`migrate()` and `baseline()` create the table that `DatabaseResources` needs
when it isn't there yet, and nothing is migrated when the version can't be
read.

> **NOTE:** the table is created for you as of RIFE2 v1.11, call `install()`
> on the `DatabaseResources` once beforehand with an earlier version.

The resource name defaults to `rife/migrations/version`, and you can
change it through `RifeConfig.migrations()` or for each instance. RIFE2
trusts the content of that resource as it is.

The methods with a `From` suffix, like `migrateFrom` and `rollbackFrom`,
don't use the stored version. You pass in the current version as an
argument and get the new one back, which leaves storing it up to you.

## Java logic steps

Some transformations can't be expressed as a single query. For those,
a `DbMigrationAction` step executes Java logic in sequence with the other
steps, using the query manager that it receives:

```java
public void up() {
    add(alterTable("users").addColumn("email", String.class, 100));
    add(manager -> {
        // fetch and transform rows with regular queries
    });
}
```

## Adopting an existing database

`baseline(version)` records a version without executing anything. This
declares that an existing schema is already at that version, so that only
the later migrations will be applied. The version has to be `0` or the
version of a registered migration:

```java
migrations.baseline(2);
migrations.migrate(); // only executes versions above 2
```

## Previewing

`preview()` generates the SQL statements of the pending migrations
without executing anything, for instance so that a DBA can review them.
Every migration starts with a SQL comment, and action steps appear as a
placeholder comment, since their Java logic can't be previewed.

```java
System.out.println(migrations.preview());
```

Migrations are meant to be run as an explicit operation from a single
place, since concurrent `migrate` calls from several instances of your
application against the same database aren't coordinated.

---

*Next learn more about [Constraints](Constraints)*