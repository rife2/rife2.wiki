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

That's the whole setup. The tables have to be there, which `install()` takes
care of during development, see
[Creating the database structure](#creating-the-database-structure). As it
stands, anybody who reaches `/admin` can use it, so
[protect it](#the-administration-itself) before it goes anywhere else.

The dashboard is at `/admin/`. Every registered entity shows up on it with its
instance count, in the menu of every page, and on its own set of routes under
its slug, which defaults to the uncapitalized simple name of the bean class:

* `/admin/article` browses the instances, page by page
* `/admin/article/add` shows and handles the addition form
* `/admin/article/edit/{id}` shows and handles the edit form
* `/admin/article/delete/{id}` shows what's about to be lost and asks first
* `/admin/article/move/{id}/up` and `/down` reorder, for ordered entities
* `/admin/article/action/{name}/{id}` performs a [custom action](#custom-actions)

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

The forms are generated from what the constraints say. A property that is
constrained to a list becomes a select, and so does an enum, a boolean becomes
a checkbox, a number becomes a number input, a text whose `maxLength` is above
255 becomes a textarea, an `email` or `url` constraint becomes an input of that
type, `maxLength` becomes the `maxlength` of the field, and `notNull` marks the
field as required. A `defaultValue` fills in the field of the add form. A date
whose format is exactly `yyyy-MM-dd`, `HH:mm` or `yyyy-MM-dd'T'HH:mm` gets the
date, time or date and time control of the browser, since that's the text
those controls submit. A `Boolean` that may be null becomes a three-way choice instead
of a checkbox, since an unticked box says nothing about which of the two
remaining answers it means. A submission is validated exactly like your own forms are, and
one that doesn't validate is shown again with the errors marked and
nothing lost.

The browse page shows the properties that are `listed(true)`, in the order
of their `position`, formatted with their `format` when they have one. When no
property is listed, it shows every property that the database keeps, except
the ordinal. An entity that isn't ordered is shown in the order of its
identifier until a column is sorted.

A field and a column are labelled with the `name` constraint of their
property, `new ConstrainedProperty("title").name("Headline")`, and otherwise
with the name of the property split into words, so `publishAt` reads
"Publish at".

Properties that are `editable(false)` are kept out of the forms, and a
forged request can't reach them either, since only the properties that a
form actually shows are ever filled in from a submission. A property that has
to hold a value while no form enters it is refused where the entity is
registered, with a `MandatoryPropertyWithoutFieldException`, since an addition
could never store it.

## Searching and sorting

The browse page has a search box when the table shows at least one column
that holds text. A search matches those columns without regard for case, and
what you type is matched as text, so `%` and `_` don't stand for anything else.

Every column whose value the database keeps can be sorted by clicking its
header, and clicking it again sorts the other way. Both end up in the URL as
`crudSearch`, `crudSort` and `crudDir=desc`, and the page as `crudOffset`, so
a search or a sort can be bookmarked, and they stay in place while you page
through the results or come back from an operation. A sort on a property that
the table doesn't show is ignored.

Above the table, the page says how many instances there are, or how many the
search matches, with a link that shows all of them again.

A page that searches or sorts doesn't show the move buttons, since an instance
moves between the rows next to it in its list, and that page doesn't show them.
A sorted page of an ordered entity has a link back to the manual order.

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
buttons, and the browse page shows the instances in that order. A new instance
goes to the end of its list. The ordinals are handed out and stored so that no
two additions that happen at the same time get the same one, and a move holds
the whole list while it happens, so simultaneous operations can't tangle it.
Within one application that's done by holding the list. Between two
applications that share a database, it relies on the unique constraint that
`install()` puts on the ordinal, see
[Creating the database structure](#creating-the-database-structure).

The ordinal has to be an `int`, or an `Integer` that is `notNull(true)`, since
the database leaves a row without one out of the comparisons that order the
list. Both are verified where the entity is registered.

An ordinal can also be restricted to another property:

```java
addConstraint(new ConstrainedProperty("ordinal").ordinal(true, "categoryId"));
```

The articles of category `12` are then one list and the articles of
category `35` are another, each ordered on its own. The property that names
the list has to be a whole number that can't be null either. It's entered when
an instance is added and left out of the edit form, so an instance stays in the
list it was added to.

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
  the same bean class in several tables. The label is the simple name of the
  class by default, and the plural adds an "s" to the label. A slug can only
  hold letters, digits, hyphens and underscores.
* `pageSize` is how many instances a page of the browse table shows, 20 by
  default.
* `role` only shows the entity to the users that have that authentication
  role, and its operations refuse everybody else with a "Not allowed" page, so
  the routes can't be reached by typing their URL either. The role is read
  from the `RoleUserIdentity` that an authentication element in front of the
  administration puts on the request, so without one an entity with a role is
  refused to everybody.
* `deletable` decides which instances get a delete button, and it's
  evaluated again when the deletion is submitted, so a forged request can't
  delete what the browse page refused. On an ordered entity that happens
  once the list of the instance is held, on the instance as it's stored then.

The options can't be changed anymore once the entity is registered, so a
configuration mistake surfaces where it was made instead of as behavior.

The options can also be created on their own and handed over, which lets them
live in a class of their own:

```java
.entity(Article.class, new CrudEntityOptions<Article>()
    .pageSize(10)
    .deletable(article -> !article.isPublished()))
```

## Saying what a field is for

The constraints say what a value has to be, while the help of a property says
what it means, underneath the field that enters it:

```java
.entity(Article.class, e -> e
    .help("title", "This is what readers see first, in lists and in search results."))
```

What you say is text, not markup, and it's written into the page as text. It
carries the `crud-help` class, so the styles of an application reach it like
anything else. Help for a property that no form enters, like the identifier or
the ordinal, would never show, so it's refused where the entity is registered.

## Grouping the fields

A long form reads better in parts. `section` puts properties together in a
titled box, in the order that you list them:

```java
.entity(Article.class, e -> e
    .section("Content", "title", "body")
    .section("Publication", "status", "featured"))
```

The sections follow each other in the order that they're declared, and the
properties that no section lists stay at the top of the form. A property
belongs to one section only, so listing it in a second one is refused where
the entity is registered, and so is a property that no form enters.

## Rendering a column

A column of the browse table shows the formatted value of its property, and
`column` replaces that with what you decide:

```java
.entity(Article.class, e -> e
    .column("status", (article, value) -> CrudCell.badge(value, article.getStatus())))
```

The renderer receives the instance and the formatted value, and returns a
`CrudCell`, or `null` to show the formatted value after all, which lets it
change only the rows that it cares about:

* `CrudCell.text` shows text, encoded like the formatted value is.
* `CrudCell.badge` shows the text as a small marker. Its optional second argument
  becomes part of the class, so a draft gets
  `<span class="crud-badge crud-badge-draft">` and your stylesheet can give it
  a color. That argument can only hold letters, digits, hyphens and
  underscores. Anything else makes the browse page fail, so a value of the
  instance only works there when its constraints keep it to such names, the
  way the `inList` of a status does.
* `CrudCell.html` writes markup into the cell as it is, so you have to encode
  the values of the instance that you put in it yourself, for instance with
  `StringUtils.encodeHtml`.

The header and the place of the column stay what the constraints made them.
A renderer for a property that the table doesn't list is refused where the
entity is registered, with an `UnlistedColumnException`.

## Changes made at the same time

An edit form remembers what its fields held when it was shown. When somebody
else saved the same instance after that, saving the form doesn't overwrite
their change. The form comes back with a message, and every field that differs
shows what is stored now. Saving again then overwrites it, knowingly.

On an ordered entity that's certain, since the update holds the list of the
instance. On one that isn't, two saves that are submitted at the very same
moment can still both go through, and the last one wins. The check covers the
fields that the form enters, and a submission that doesn't come from the form,
like a script that posts the fields itself, isn't checked at all.

The operations of an ordered list wait for each other, for 30 seconds at the
most. An operation that has waited longer than that fails with an error. When
the database refuses one of them to break a deadlock with another, the
operation isn't performed and you're asked to submit it again or try again.
Nothing is retried by itself, since a hook can do work elsewhere that a retry
would repeat.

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

The handler returns the message to show, or `null` to show none. A handler
that writes a response of its own prints it and calls `c.respond()`, and the
administration leaves that response alone.

An action can be limited to the instances it applies to with
`visibleWhen`, which is evaluated again when the action is performed, and
`confirm()` makes it ask first. Both are given in a fourth argument:

```java
.action("publish", "Publish", (c, article) -> {
    article.setStatus("published");
    manager.save(article);
    return "The article has been published.";
}, a -> a.visibleWhen(article -> !"published".equals(article.getStatus())).confirm())
```

The name of an action can only hold letters, digits, hyphens and underscores,
since it's part of the URL. An action that needs its own class can extend
`CrudAction` and be registered as an instance.

Its route is `action/` followed by the name of the action and the identifier,
`/admin/article/action/publish/12` in this case. Opening that URL only shows
what the action is about to act on, and only a POST performs it.
[CRUD Hooks](CRUD-Hooks#custom-actions-and-ordered-entities) says what a
handler can count on when the entity is ordered.

## Changing the way it looks

The administration hands out its own stylesheet, from a route of its own under
the group that it's mounted in, so everything it needs travels in the RIFE2 jar
and nothing has to be served alongside it. The name of that route holds a
fingerprint of the styles, so a browser is told to keep it for a year and asks
for a new one only when it actually changes.

Those styles are written against custom properties, which is what makes them
yours to change without replacing anything:

```css
.crud-admin {
    --crud-accent: #7a3ea1;
    --crud-radius: 2px;
}
```

The colors on offer are `--crud-bg`, `--crud-surface`, `--crud-ink`,
`--crud-muted`, `--crud-border`, `--crud-control-border`, `--crud-accent`,
`--crud-accent-ink`, `--crud-danger`, `--crud-danger-ink`, `--crud-focus`,
`--crud-good-bg`, `--crud-warn-bg`, `--crud-error-bg` and `--crud-target-bg`.
The layout and the type are set with `--crud-font`, `--crud-font-size`,
`--crud-width`, `--crud-radius`, `--crud-gap` and `--crud-cell-pad`.

The pages follow the light or dark appearance of the system. Each color holds
both of its values with `light-dark()`, apart from `--crud-focus`, which
follows the accent, so a plain value like the one above is
used in both appearances, while giving both keeps them apart:

```css
.crud-admin {
    --crud-accent: light-dark(#7a3ea1, #c79be6);
}
```

Setting `color-scheme: light` or `color-scheme: dark` on `.crud-admin` keeps
the pages in one appearance.

All of these styles sit in a cascade layer named `crud`, so any style of your
own takes precedence over them, without having to be more specific than the
one it replaces.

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
.crud-entity-article .crud-col-title { width: 40%; }
```

The class is `crud-entity-` followed by the slug of the entity, and the pages
that belong to no entity in particular, like the dashboard, carry none of them.

Every page also says what kind of page it is, with `crud-page-` followed by
`dashboard`, `browse`, `add`, `edit`, `delete` or `action`, since an addition
and a change are otherwise the same form to anything that styles them. A move
only answers a POST and redirects, so `crud-page-move` only shows on the page
that refuses a move to somebody without the role of the entity.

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

The rest of the pages are marked the same way, for the parts that you're most
likely to want to change:

- The header and the cells of a column, and its line in the details before a
  deletion or an action, carry `crud-col-` followed by the name of the
  property, and `crud-type-text`, `crud-type-number`, `crud-type-bool` or
  `crud-type-date` for the kind of value that it holds. Numbers are aligned
  at the end of their column.
- A boolean shows as Yes or No, in `crud-bool` with `crud-bool-yes` or
  `crud-bool-no`.
- Every row has the id `crud-row-` followed by its identifier. After an edit,
  a move or an action, the list comes back on the page it was on, with the
  row that was changed highlighted in `--crud-target-bg` when it's still
  shown there.
- A field of a form is `crud-field` and `crud-field-` followed by the name of
  the property, and a checkbox field also has `crud-checkfield`, which puts
  the checkbox before its label.
- The page links underneath a list are `crud-page`, with `crud-page-current`
  for the page that is shown and `crud-page-disabled` for a link that leads
  nowhere from it.
- A cell that a renderer fills with markup holds it in `crud-cell-html`.
- The message at the top of a page is `crud-flash`, with `crud-flash-good`
  when something happened, `crud-flash-warn` when it didn't, and
  `crud-flash-error` when the database refused it.
- `crud-hidden` holds text that only a screen reader reads, like the name of
  the row that an Edit button belongs to.

On a narrow screen, each row of a list is shown as a card that labels its
values with the names of their columns.

## The administration itself

```java
new CrudAdmin(datasource)
    .title("Backstage")
    .environment("staging")
    .link("Website", "https://example.com")
    .entity(Article.class)
```

The entities that are registered are handed out by `getEntities()`, which is
how you reach the `CrudEntity` of one, for instance to ask it for
`getUndisplayableProperties()`.

`title` names the administration on every page. `environment` shows the
name of the deployment in the header, so that staging can't be mistaken
for production. `link` adds entries of your own to the menu.

The messages that an operation reports back to the next page are kept in the
HTTP session, so the administration creates one. The datasource has to support
transactions, which is verified on the first operation that stores something,
with a `TransactionsRequiredException`. The text of the pages is in English.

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
[database migrations](Database-Migrations) instead. An entity whose table is
already there is skipped, so `install()` can be called on every startup.

The table of an ordered entity gets a unique constraint on its ordinal,
together with the property that the ordinal is restricted to when there is
one. A schema that evolves through migrations has to declare that constraint
itself, since what keeps two applications that share the database from giving
two instances the same ordinal is that constraint. On a restricted ordinal
it's also the index that the statement which holds a list goes through, so
that holding one list doesn't touch the rows of the others.
