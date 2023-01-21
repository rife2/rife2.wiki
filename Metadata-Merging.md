When the RIFE2 bytecode instrumentation agent is active (instructions
in the [Continuations section](Continuations)), you can use the metadata merging
feature. This an automated method to add metadata to classes without having any
additional code nor annotations inside those classes themselves.

## MetaData class name suffix

Metadata merging relies on a simple nomenclature rule, when RIFE2 finds a class
that has the same name and package as another class but with an added `MetaData`
suffix, and that class implements `MetaDataMerged`, the first class will be
modified and merged with the features of the sibling `MetaData` class.

An example will make this very clear, let's continue with our `Person` class,
but revert it to the original POJO (plain old Java object).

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

Thanks to the metadata merging feature, you can now create this sibling class:

```java
public class PersonMetaData extends MetaData {
    public void activateMetaData() {
        addConstraint(new ConstrainedBean()
            .defaultOrder("name"));

        addConstraint(new ConstrainedProperty("name")
            .maxLength(20)
            .notNull(true));
    }
}
```
> **NOTE** : The `MetaData` class implements the `MetaDataMerged` interface, so
> simply extending `MetaData` will let RIFE2 know that it should be considered
> for merging into the POJO.

## Cast to interfaces to use metadata features

Since your Java compiler has no way to know that the metadata merging will
happen, you'll have to lend it a hand by casting your object instance to either
the `Validated` or `Constrained` interfaces, depending on what you want to use.

To allow the `add` route in our example to work with metadata merging, you could  
for instance change it as such:

```java
Route add = post("/add", c -> {
    var person = c.parametersBean(Person.class);
    var validated = (Validated)person;
    if (!validated.validate()) {
        validated.getValidationErrors().forEach(e ->
            c.print(e.getSubject() + ":" + e.getIdentifier() + "<br>"));
    } else {
    //...
```

## Access the bean instance

Even when using metadata merging, it's still possible to access the bean
instance that is being constrained, `MetaData` implements `MetaDataBeanAware`,
which signals to RIFE2 that it should send the instance of the bean to the
metadata class right after instantiation.

Using the `setMetaDataBean(Object bean)` and `retrieveMetaDataBean()` methods
offer full access to the bean instance when metadata is being set up and used.

---

*Next learn more about [Validation](Validation)*