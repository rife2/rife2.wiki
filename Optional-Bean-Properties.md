In modern Java, bean getters often return an `Optional` to make it explicit
that a value can be absent. RIFE2 supports this transparently: keep your
field and setter with the plain type, wrap the getter's return value in an
`Optional`, and everything keeps working as if it was a regular property.

> **NOTE:** Optional bean properties are supported as of RIFE2 v1.10.

## Return Optional from your getters

Let's tweak the `Person` bean from the
[generic query manager example](Generic-Query-Manager) and make the name
getter express that a person might not have a name yet:

```java
public class Person {
    private Integer id_;
    private String name_;

    public void    setId(Integer id)    { id_ = id; }
    public Integer getId()              { return id_; }
    public void    setName(String name) { name_ = name; }

    public Optional<String> getName() {
        return Optional.ofNullable(name_);
    }
}
```

Standard JavaBeans introspection refuses to pair `getName()` and
`setName()` because their types differ, and would silently treat `name` as
a read-only property. RIFE2 detects this pattern and pairs the setter
itself, so `name` simply remains a regular read-write property.

## Everything keeps working

You don't have to change anything else, the rest of RIFE2 treats the
property as if it was declared with the plain type. The value is unwrapped
when it's read, and an empty `Optional` means the same as `null`:

* `c.parametersBean(Person.class)` keeps populating the name from a
  submitted form
* [validation](Validation) checks the unwrapped value, an empty `Optional`
  is simply an absent value
* the [generic query manager](Generic-Query-Manager) still creates a
  column for the plain type, stores the unwrapped name, and restores a
  `NULL` column as an empty `Optional`
* [form generation](Form-Generation) keeps creating the same form fields
* JSON serialization writes the unwrapped value and restores it again

This also applies to your own code that uses `BeanUtils`: the property
descriptors report the `Optional`'s value type from `getPropertyType()`
and the paired setter from `getWriteMethod()`, so generic bean code
doesn't need to do anything special either.

One thing to keep in mind: a setter with a primitive parameter can't
receive an absent value, so a blank form submission leaves such a
property untouched. Declare the setter with the boxed type when you want
a blank submission to clear the property.

## Setters with an Optional parameter

A setter that takes the `Optional` itself, like
`setName(Optional<String> name)`, works too, RIFE2 will wrap the values
that it sets. Since `Optional` method parameters are generally advised
against in Java, prefer the plain setter from the example above.

If other code writes to your bean with plain reflection, add a plain-typed
setter next to the `Optional` one, RIFE2 automatically prefers it and any
code can invoke it directly.

## What isn't unwrapped

`OptionalInt`, `OptionalLong` and `OptionalDouble` properties are left
untouched and behave like any other property type.

Don't wrap collection properties in an `Optional`, return an empty
collection instead. This is also what the Java recommendations advise, and
database relationship collections rely on it. The same goes for
many-to-one relationship properties, keep those plainly typed too.

---

*Next learn more about [Constraints](Constraints)*
