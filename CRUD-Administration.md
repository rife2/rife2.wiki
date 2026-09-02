The constraints that you already give your beans for
[validation](Validation) and the [generic query manager](Generic-Query-Manager)
are enough to administer them. `CrudAdmin` is a router that turns registered
bean classes into a complete administration: browsing with pagination,
adding, editing and deleting through generated forms, and manual reordering
when a bean asks for it.

```java
public void setup() {
    group("/admin", new CrudAdmin(datasource)
        .entity(Person.class)
        .entity(Article.class, e -> e.pageSize(10)));
}
```

That's the whole setup. Every registered entity shows up on a dashboard
with its instance count, in the menu of every page, and on its own set of
routes under its slug, which defaults to the uncapitalized simple name of
the bean class:

* `/admin/article` browses the instances, page by page
* `/admin/article/add` shows and handles the addition form
* `/admin/article/edit/{id}` shows and handles the edit form
* `/admin/article/delete/{id}` shows what's about to be lost and asks first
* `/admin/article/move/{id}/up` and `/down` reorder, for ordered entities

## What a bean has to be

A bean that is administered has to validate, which it does by extending
`Validation` or `MetaData`, by carrying a metadata class of its own that is
merged into it, or by implementing `Validated` itself. That's what an
administration reports through: a bean that validates nothing has nowhere to
say that a submitted value couldn't be read at all, so every operation on it
would report that it succeeded. One that doesn't validate is refused with an
`UnvalidatedBeanException` where it's registered.

It also needs a constructor without arguments, since every operation
constructs an instance, and that is verified when it's registered as well
rather than on the first request that reaches it.

Every bean also needs an identifier: an `int` or `Integer` property that can
be read and written and that the database keeps, which the administration
assigns instead of asking for. Which property that is comes from the
`identifier` constraint, and a bean that doesn't declare one has to call it
`id`.

Beyond the identifier, constraints aren't required, but without them the
administration only has the properties of the bean to go by and falls back to
its defaults for everything else.

## The constraints drive everything

There's no configuration format to learn, the administration reads the same
[constraints](Constraints) that the rest of RIFE2 does:

```java
public class Article extends MetaData {
    // ...

    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("id").identifier(true).editable(false));
        addConstraint(new ConstrainedProperty("title").notNull(true).maxLength(60).listed(true).position(0));
        addConstraint(new ConstrainedProperty("status").inList("draft", "published").defaultValue("draft").listed(true).position(1));
        addConstraint(new ConstrainedProperty("featured").listed(true).position(2));
        addConstraint(new ConstrainedProperty("body").maxLength(2000));
        addConstraint(new ConstrainedProperty("ordinal").ordinal(true));
    }
}
```

The forms are generated from what the constraints say: a property that is
constrained to a list becomes a select, a boolean becomes a checkbox, a
text longer than 255 characters becomes a textarea, an `email` or `url`
constraint becomes an input of that type, and `notNull` marks the field as
required. A `Boolean` that may be null becomes a three-way choice instead
of a checkbox, since an unticked box says nothing about which of the two
remaining answers it means. A submission is validated exactly like your own forms are, and
one that doesn't validate is shown again with the errors marked and
nothing lost.

The browse page shows the properties that are `listed(true)`, in the order
of their `position`, formatted with their `format` when they have one.
Properties that are `editable(false)` are kept out of the forms, and a
forged request can't reach them either, since only the properties that a
form actually shows are ever filled in from a submission.

## What it doesn't show

Some properties have nothing that a table cell or a form field can do with
them, and those are left out of every page: the content of a file, a
relationship that points at several instances or that points back at the one
holding it, and anything that holds several values at once. A relationship
that points at one other instance is stored as the identifier of it, so that
one shows and enters as the number that it is.

A property that is quietly left out is a property that nobody is able to look
for, so the administration says which ones they are and why, once, when it
starts:

```
The administration of 'com.example.Article' doesn't show or enter:
  avatar : the content of a file needs a field that uploads one
  tags : a relationship to several instances needs a control that picks them
```

The same thing is there to be asked about, through
`CrudEntity.getUndisplayableProperties()`, which hands over the properties by
the reason that each of them isn't shown.

## Manual ordering

A property that is constrained with `ordinal(true)` gives the entity move
buttons, and the browse page shows the instances in that order. The
ordinals are handed out and stored so that no two additions that happen at
the same time get the same one, and a move holds the whole list while it
happens, so simultaneous operations can't tangle it.

An ordinal can also be restricted to another property:

```java
addConstraint(new ConstrainedProperty("ordinal").ordinal(true, "categoryId"));
```

The articles of category `12` are then one list and the articles of
category `35` are another, each ordered on its own.

## Tailoring an entity

The lambda of `entity()` receives the options of that entity:

```java
.entity(Article.class, e -> e
    .slug("articles")
    .label("Article").labelPlural("Articles")
    .table("press_articles")
    .pageSize(10)
    .role("editors")
    .deletable(article -> !article.isPublished()))
```

* `slug` changes the URL part, `label` and `labelPlural` change what the
  pages call the entity, and `table` stores it in another table than the
  one the query manager derives, which also makes it possible to administer
  the same bean class in several tables.
* `role` only shows the entity to the users that have that authentication
  role, and its operations refuse everybody else, so the routes can't be
  reached by typing their URL either.
* `deletable` decides which instances get a delete button, and it's
  evaluated again when the deletion is submitted, so a forged request can't
  delete what the browse page refused.

The options can't be changed anymore once the entity is registered, so a
configuration mistake surfaces where it was made instead of as behavior.

## Saying what a field is for

The constraints say what a value has to be, while the help of a property says
what it means, underneath the field that enters it:

```java
.entity(Article.class, e -> e
    .help("slug", "This is what the address of the article ends with."))
```

What you say is text, not markup, and it's written into the page as text. It
carries the `crud-help` class, so the styles of an application reach it like
anything else.

## Hooks

When something of your own has to happen while an operation is performed,
give it to the hooks of the entity options. A before hook can refuse the
operation with a message that the user gets to read, and an after hook
runs inside the transaction of the operation, so throwing from it takes
the whole operation back:

```java
.entity(Article.class, e -> e
    .beforeAdd((c, article) -> article.isSpam() ? "This looks like spam." : null)
    .afterDelete((c, article) -> audit.deleted(c, article)))
```

[CRUD Hooks](CRUD-Hooks) covers all eight hooks, including the ones for
reordering, what they guarantee, and the rules that apply when an
administered bean implements the query manager's own callbacks.

## Custom actions

An action adds a button of your own to every row of the browse table,
performed through a POST request just like the generated operations:

```java
.entity(Article.class, e -> e
    .action("publish", "Publish", (c, article) -> {
        article.setStatus("published");
        manager.save(article);
        return "The article has been published.";
    }))
```

An action can be limited to the instances it applies to with
`visibleWhen`, which is evaluated again when the action is performed, and
`confirm()` makes it ask first. An action that needs its own class can
extend `CrudAction` and be registered as an instance.

## Changing the way it looks

The administration hands out its own stylesheet, from a route of its own under
the group that it's mounted in, so everything it needs travels in the RIFE2 jar
and nothing has to be served alongside it. The name of that route holds a
fingerprint of the styles, so a browser is told to keep it forever and asks for
a new one only when it actually changes.

Those styles are written against custom properties, which is what makes them
yours to change without replacing anything:

```css
.crud-admin {
    --crud-accent: #7a3ea1;
    --crud-radius: 2px;
}
```

The ones on offer are `--crud-bg`, `--crud-surface`, `--crud-ink`,
`--crud-muted`, `--crud-border`, `--crud-accent`, `--crud-accent-ink`,
`--crud-danger`, `--crud-error-bg`, `--crud-good-bg`, `--crud-warn-bg`,
`--crud-radius` and `--crud-gap`. A dark scheme is set up by giving those same
properties other values, so changing one of them changes both.

Your own stylesheet reaches the pages through the head of them:

```java
group("/admin", new CrudAdmin(datasource)
    .head("<link rel=\"stylesheet\" href=\"/css/admin.css\">")
    .entity(Article.class));
```

What you add is written into the page as it stands, so it's yours to make sure
that it holds what you mean it to hold.

Every page also says which entity it belongs to, so that the styles of one
don't have to be the styles of all of them:

```css
.crud-entity-article .crud-table td:first-child { width: 40%; }
```

The class is `crud-entity-` followed by the slug of the entity, and the pages
that belong to no entity in particular, like the dashboard, carry none of them.

Every page also says what kind of page it is, with `crud-page-` followed by
`dashboard`, `browse`, `add`, `edit`, `delete` or `action`, since an addition
and a change are otherwise the same form to anything that styles them:

```css
.crud-page-edit .crud-form { border-left: 3px solid var(--crud-accent); }
```

The controls of a form say what kind of control they are, with `crud-input`,
`crud-textarea`, `crud-select` and `crud-checkbox`, while a single one of them
is reached through the id that it carries, which is `crud-` followed by the
name of the property:

```css
.crud-select { text-transform: uppercase; }
#crud-title { font-size: 1.4rem; }
```

## The administration itself

```java
new CrudAdmin(datasource)
    .title("Backstage")
    .environment("staging")
    .link("Website", "https://example.com")
    .entity(Article.class)
```

`title` names the administration on every page. `environment` shows the
name of the deployment in the header, so that staging can't be mistaken
for production. `link` adds entries of your own to the menu.

Authentication and CSRF protection aren't provided by this router itself,
you compose them from the outside by preceding the group that the
administration is mounted in with the corresponding elements, just like
you do for your own routes. See [Protected Routes](Protected-Routes) and
[CSRF Protection](CSRF-Protection), and use `role()` to divide the
entities between the people that may reach them.

## Creating the database structure

`install()` creates the tables of every registered entity and `remove()`
drops them:

```java
new CrudAdmin(datasource)
    .entity(Article.class)
    .install();
```

This is a convenience for development, where the structure follows the
beans that are being written. An application evolves its schema with
[database migrations](Database-Migrations) instead. The table of an
ordered entity gets a unique constraint on its ordinal, combined with the
restriction when there is one — a schema that evolves through migrations
declares that constraint itself. An entity whose table is already there is
skipped, so `install()` can be called on every startup.
