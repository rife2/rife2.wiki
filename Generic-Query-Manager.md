In Java, your domain models are often expressed as beans that encapsulate
state in a standard and generic manner. RIFE2 can leverage this beans
structure and generate many of your SQL queries automatically through the
`GenericQueryManager`. The only requirement is that your bean has an `id`
property, which will be used as the primary key of your table and for any other
database operations that require the identification of a single object instance.

## Create a bean for your model

For instance, let's change the [query builder example](Query-Builders) by
introducing a `Person` bean:

```java
public class Person {
    private Integer id_;
    private String name_;

    public void    setId(Integer id)    { id_ = id; }
    public Integer getId()              { return id_; }
    public void    setName(String name) { name_ = name; }
    public String  getName()            { return name_; }
}
```

> **NOTE:** the table and column names come from the bean and its properties,
> and aren't quoted. A property whose name is a reserved word of your database
> fails when the table is installed, for instance `value` on H2 2.x. Rename
> the property, or for H2 add `;NON_KEYWORDS=VALUE` to the JDBC URL.

## Replace all queries with simple method calls

Instead of writing the SQL queries yourself with the query builder, you can now
use a `GenericQueryManager` for that class and directly perform the database
operations with it.

The whole upper section of the previous example with all the queries, can be
replaced with:

```java
    // ...
    Datasource datasource = new Datasource(
        "org.h2.Driver", "jdbc:h2:./embedded_dbs/h2/hello", "sa", "", 5);
    GenericQueryManager<Person> manager =
        GenericQueryManagerFactory.instance(datasource, Person.class);
    // ...
```

The `install` element now simply becomes:

```java
    manager.install();
```

Similarly for the `remove` element:

```java
    manager.remove();
```

To store the bean from the addition form, we can now write:

```java
    var person = c.parametersBean(Person.class);
    manager.save(person);
```

`save` doesn't check the bean's [constraints](Constraints), so a value that's
too long for its column only shows up as an error of the database. When the
bean has constraints, call its `validate()` before saving it, also when its
values don't come from a form.

`save` updates the row with the bean's identifier, and when there's no such
row, it inserts the bean as a new row. So a bean whose row was deleted in the
meantime, for instance by someone else in an administration, is stored again.
When the row has to exist, call `update` instead, it returns `-1` when there's
no row with the bean's identifier, or when a
[callback](CRUD-Hooks#the-beans-own-callbacks) cancelled the update:

```java
    if (manager.update(person) == -1) {
        c.print("This person couldn't be updated, it may have been removed.");
    }
```

> **NOTE:** a `Date` or `Instant` property is stored in a column without a
> time zone, like `TIMESTAMP`, as the wall time of the JVM's zone. A `Date` is
> read back as a wall time in RIFE2's default time zone, which is the JVM's
> unless you set another one with `RifeConfig.tools().setDefaultTimeZone()`.
> What you read back matches while both stay the same zone, but the hour that
> repeats when daylight saving time ends can't be told apart, and moving the
> server to another zone shifts every stored moment. Run the JVM in UTC, for
> instance with `-Duser.timezone=UTC`, and leave RIFE2's default time zone
> unset, when stored moments have to be exact.

Finally, listing all the names can now be done like this:

```java
    manager.restore(person -> c.print(person.getName() + "<br>"));
```

> **TIP** : You can find this [generic query manager example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloGenericQueryManager.java) in the RIFE2 GitHub repository.

## Customize queries

When you restore the person entries like above, you'll notice that they're
sorted in the order they've been added to the database, which is the natural
sort order. You'll probably want this to be the alphabetical order of the names
instead. Instead of writing queries from scratch like in the previous example,
you can get the queries that the `GenericQueryManager` uses as a base and
customize them for your needs.

For instance:

```java
    manager.restore(manager.getRestoreQuery().orderBy("name"),
        person -> c.print(person.getName() + "<br>"));
```

You can find the [complete example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloGenericQueryManager.java)
in the RIFE2 GitHub repository.

## Parameterized queries

> **NOTE:** parameterized restore and count queries are available as of RIFE2 v1.10.

The customized queries above put their values directly into the SQL. When
the values come from user input, or when you run the same query over and
over with different values, you can use where parameters instead and
provide the values through a prepared statement handler:

```java
var query = manager.getRestoreQuery()
    .whereParameter("lastname", "=")
    .orderBy("firstname");

var smiths = manager.restore(query, new DbPreparedStatementHandler<>() {
    public void setParameters(DbPreparedStatement statement) {
        statement.setString("lastname", "Smith");
    }
});
```

The values are then bound by the database driver, and you can execute the
same query instance again and again with different values.
`whereParameterAnd` and `whereParameterOr` add more parameters, and
`whereParameters(Class)` generates a parameter for each property of a bean
class, with the name of that property. There are also handler variants of
`restoreFirst`, `count`, and the `DbRowProcessor` and `BeanFetcher`
versions of `restore`.

In the [Constraints](Constraints) section you'll learn how to add constraints to your JavaBean to
customize and enhance the behavior of the `GenericQueryManager`.

## Many-to-many and many-to-one

RIFE2 also supports many-to-many and many-to-one relationships in the
`GenericQueryManager`, all that is required is for you to set up the necessary
constraints with `manyToMany()`, `manyToManyAssociation()`, `manyToOne()`, and
`manyToOneAssociation()`. There are useful options to consider for these
constraints, so make sure to look at the available methods in
`ConstrainedProperty`.

When installing the `GenericQueryManager` database structure, the necessary
join tables will be created for many-to-many to work properly. Make sure to
create the structure for each bean class that is involved in the database
relationship, and to do so in the right order.

Imagine we have two bean classes: `Friend` and `Email` where each friend can 
have multiple emails.

```java
public class Email extends MetaData {
    private Integer id_;
    private String email_;
    private Friend friend_;

    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("id")
            .identifier(true));
        addConstraint(new ConstrainedProperty("email")
            .notNull(true)
            .maxLength(50)
            .email(true));
        addConstraint(new ConstrainedProperty("friend")
            .manyToOne());
    }
    // setters and getters
}
```

```java
public class Friend extends MetaData {
    private Integer id_;
    private String name_;
    private List<Email> emails_;

    public void activateMetaData() {
        addConstraint(new ConstrainedBean()
            .defaultOrder("name"));

        addConstraint(new ConstrainedProperty("id")
            .identifier(true));
        addConstraint(new ConstrainedProperty("name")
            .notNull(true)
            .maxLength(20));
        addConstraint(new ConstrainedProperty("emails")
            .manyToOneAssociation());
    }
    // setters and getters
}
```

These can now be installed like this:

```java
var friends = GenericQueryManagerFactory.instance(datasource, Friend.class);
var emails = GenericQueryManagerFactory.instance(datasource, Email.class);
friends.install();
emails.install();
```
> **NOTE:** Friends need to be installed before emails, since the many-to-one
> relationship will create a foreign key from the email table to the friend.
 
The rest of the `GenericQueryManager` will understand when to use the `friend`
property of an `Email` instance, and when to use the `emails` property of a
`Friend` instance.

You can simply continue using statements like:

```java
friends.save(friend);

friends.restore(friend -> {
    // do something with the instance
});
```

> **TIP** : You can find a [complete example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloValidation.java)
of how to use database relationships with the `GenericQueryManager` in the RIFE2
GitHub repository.

## Lazy loading

RIFE2 supports lazy loading of many-to-many and many-to-one relationship
collections, this is achieved through bytecode manipulation and requires the
RIFE2 agent to be activated. Please follow the instructions in the
[continuations](Continuations) section for more information.

---

*Next learn more about [Database Migrations](Database-Migrations)*