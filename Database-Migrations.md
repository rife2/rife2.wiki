RIFE2 provides declarative database migrations that evolve your schema
with explicitly registered version steps.

> **NOTE:** database migrations are available as of RIFE2 v1.10.

Nothing is discovered or executed implicitly: you register each migration
by hand with a version number, and you decide when migrations run. There's
no classpath scanning, no automatic execution at startup, and no diffing.

## Writing a migration

A migration extends `DbMigration` and declares its steps in `up()`. Steps
are query builders, literal SQL statements, or Java logic:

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
regular [query builders](Query-Builders) that are bound to the datasource
that is being migrated. Creating a builder doesn't add a step, every step
is explicitly added with `add`.

## Making a migration reversible

A migration that extends `DbMigration` directly is irreversible, rolling
it back raises `IrreversibleMigrationException`. To make a migration
reversible, extend `ReversibleDbMigration` instead and also declare the
reverse steps in `down()`:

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

The base class you pick declares the reversibility, it's visible right in
the class declaration.

## Registering and running

Migrations are registered on a `DbMigrations` instance with strictly
increasing version numbers, this list is the complete migration history of
your application:

```java
var migrations = new DbMigrations(datasource)
    .state(DatabaseResourcesFactory.instance(datasource))
    .add(1, new CreateArticles())
    .add(2, new AddPublicationDate());
migrations.migrate();
```

`migrate()` looks at the current version, executes only the migrations
that haven't been applied yet, and records the new version. Running it
again does nothing until you register a higher version. `rollback()`
reverses the last applied migration, and both methods accept an explicit
target version.

Each migration executes inside a transaction together with its version
update: when a step fails, that migration's changes and the version roll
back together. Note that not every database can roll back DDL, there a
failed migration can leave part of its schema changes behind.

## Version state

The current version is stored as the content of a resource through the
[resource abstraction](Resource-Abstraction). Use `DatabaseResources` to
store it in the same database, it has to be installed explicitly
beforehand, or `DirectoryResources` to store it as a plain file:

```java
var migrations = new DbMigrations(datasource)
    .state(new DirectoryResources(new File("data")), "schema/version")
    .add(1, new CreateArticles());
```

The resource name defaults to `rife/migrations/version` and can be changed
through `RifeConfig.migrations()` or per instance. The content of the
state resource is trusted as-is.

The methods with a `From` suffix, like `migrateFrom` and `rollbackFrom`,
don't use the stored version: the current version is passed in as an
argument and the new one is returned, storing it is up to the caller.

## Java logic steps

Some transformations can't be expressed as a single query. A
`DbMigrationAction` step executes Java logic in sequence with the other
steps, using the query manager that is passed in:

```java
public void up() {
    add(alterTable("users").addColumn("email", String.class, 100));
    add(manager -> {
        // fetch and transform rows with regular queries
    });
}
```

## Adopting an existing database

`baseline(version)` records a version without executing anything, this
declares an existing schema to already be at that version so that only
later migrations will be applied:

```java
migrations.baseline(3);
migrations.migrate(); // only executes versions above 3
```

## Previewing

`preview()` generates the SQL statements of the pending migrations
without executing anything, for instance to hand to a DBA for review.
Every migration starts with a SQL comment, action steps appear as a
placeholder comment since their Java logic can't be previewed.

```java
System.out.println(migrations.preview());
```

Migrations are meant to be run as an explicit operation from a single
place, concurrent `migrate` calls from several application instances
against the same database aren't coordinated.

---

*Next learn more about [Constraints](Constraints)*