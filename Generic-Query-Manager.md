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

Finally, listing all the names can now be done like this:

```java
    manager.restore(person -> c.print(person.getName() + "<br>"));
```

## Customizing queries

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

You can find the complete example in the RIFE2 repository:  
https://github.com/gbevin/rife2/blob/main/app/src/main/java/rife/HelloGenericQueryManager.java

In the next section you'll learn how to add constraints to your JavaBean to
customize and enhance the behavior of the `GenericQueryManager`.

---

*Next learn more about [Constraints](Constraints)*