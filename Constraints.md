Applications benefit from an easy way to obtain the type, the accepted limits,
and the behavioural patterns of data elements. RIFE2 provides the capability to
add a collection of constraints to bean properties and to retrieve this
information later.

## What are constraints?

The main purpose of a constraint is to alter the standard behaviour of a data
type and to define additional limits or constraints. The meta-data that's
provided through constraints can be used elsewhere to gather more information
about how to correctly integrate the added limits.

For example, a constraint could specify that the length of text is limited to
30 characters, other layers of the system can query this information and act
accordingly:

* an HTML form builder can create a field that doesn't allow the entry of
  longer text
* a SQL query builder can limit the size of the column in which the text will
  be stored when the table is created
* a validation system can check if the text doesn't exceed 30 characters and
  provide appropriate information when violated

## Constrained properties

RIFE2 constraints will typically be added through `ConstrainedProperty`
instances.

Let's tweak the `Person` bean in the [previous example](Generic-Query-Manager)
and add a constraint to make the name mandatory and limit its length to 20
characters:

```java
import rife.validation.*;

public class Person extends MetaData {
    private Integer id_;
    private String name_;

    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("name")
            .maxLength(20)
            .notNull(true));
    }

    public void    setId(Integer id)    { id_ = id; }
    public Integer getId()              { return id_; }
    public void    setName(String name) { name_ = name; }
    public String  getName()            { return name_; }
}
```

As of RIFE2 v1.11, the length of a number counts its digits the way the
database column does, without the sign or the decimal point. `precision` sets
that same length, and with a `scale` the digits after the point are rounded
to it, so `.precision(5).scale(2)` accepts `-999.99` and `12.345`, while it
refuses `999.995`, which rounds to `1000.00`.

As of RIFE2 v1.11, the length of a `byte[]` is its number of bytes, so
`minLength` and `maxLength` limit the size of a file's content, and
`notEmpty` refuses content without any bytes.

As of RIFE2 v1.10, you can mark a constrained property with `file` to
indicate that it receives its content through file uploads. When you fill
a bean for a group, this will leave the stored content untouched when no
upload arrived. A constrained property can also map to a database column
with a different name than the property, through `columnName`:

```java
        addConstraint(new ConstrainedProperty("name")
            .columnName("full_name")
            .maxLength(20)
            .notNull(true));
```

The constraints are added in an `activateMetaData()` method, which will be lazily
called at most once when RIFE2 queries for a bean's constraints. You can also
add the constraints in the class' constructor, but you'll have to pay the
penalty of the constraints setup for every instance, regardless of whether the
constraints are being used or not.

When you use this version of the `Person` class without changing anything else
in the previous example, at first glance it looks like nothing is changed.
However, try providing a name that exceeds 20 characters, you'll now see a 
database exception because the database is enforcing that through the table
definition.

> **NOTE** : If you don't see the database exception, you might have to remove
> and re-install the database structure of this example.

Obviously, instead of triggering a database exception, you'd want to tell the
user that the length was exceeded.

RIFE2's validation API directly integrates with constraints, so all you need to
do is to call `validate()` on the bean instead, and when it returns `false`,
handle the validation errors.

For example, let's tweak the `add` route:

```java
Route add = post("/add", c -> {
    var person = c.parametersBean(Person.class);
    if (!person.validate()) {
        person.getValidationErrors().forEach(e ->
            c.print(e.getSubject() + ":" + e.getIdentifier() + "<br>"));
    } else {
        manager.save(person);
        c.print("Added " + person.getName() + "<br><br>");
    }
    c.print("<a href='" + c.urlFor(addForm) + "'>Add more</a><br>");
    c.print("<a href='" + c.urlFor(list) + "'>List names</a><br>");
});
```

Note that `parametersBean` will only fill in the properties that can be
edited. When a property is constrained with `editable(false)`, for instance an
`id` that the database generates, RIFE2 ignores the parameter with that name,
even when the request sends it. If you need such a value, to know which bean
to update for instance, you can read it yourself with `c.parameterInt("id")`.
Otherwise the property stays empty and the bean can fail its validation,
which can be confusing if you're not expecting it.

## Constrained beans

RIFE2 also supports providing constraints that apply to the bean as a whole,
providing additional information to the bean as a whole or to a group of
properties.

For instance, let's further tweak the `Person` bean and indicate what the
default sort order should be:

```java
    public void activateMetaData(){
        addConstraint(new ConstrainedBean()
           .defaultOrder("name"));
        //...
```

Now we can change the `list` route and remove the customized restore query,
using the generated default instead because RIFE2 now knows that it should
take the default order constraint into account:

```java
    Route list = get("/list", c -> {
        manager.restore(person -> c.print(person.getName() + "<br>"));
        //...
```

> **TIP** : You can find a [complete example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloValidation.java)
of how to use constraints in the RIFE2 GitHub repository.

## Dynamic constraints

The constraints have so far been set up to be identical for each bean instance.
Since they are expressed in Java, you can use any language feature to
dynamically add the constraints, based on any criteria that are appropriate 
for your use case. You can do this in the constructor or the `activateMetaData()`
method, but also on individual bean instances.

For example, imagine you have an additional `language` property on the person
bean. Adding the following constraint to one instance indicates the list of
language options that apply to that instance alone:

```java
var person = new Person();
person.addConstraint(new ConstrainedProperty("language")
    .inList("nl", "fr", "en"));
```

---

*Next learn more about [Metadata Merging](Metadata-Merging)*