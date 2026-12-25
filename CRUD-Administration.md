`CrudAdmin` turns your beans into a complete administration, from the same
constraints that you already give them for [validation](Validation) and the
[generic query manager](Generic-Query-Manager). You get pages to browse the
instances, forms to add, edit and delete them, and move buttons when a bean
has a manual order.

> **NOTE:** the CRUD administration is available as of RIFE2 v1.11.

`CrudAdmin` is a router, so you add it to your site like any other group:

```java
public void setup() {
    group("/admin", new CrudAdmin(datasource)
        .entity(Person.class)
        .entity(Article.class, e -> e.pageSize(10)));
}
```

The tables have to exist, which `install()` takes care of during development,
see [Creating the database structure](#creating-the-database-structure).
Anybody who reaches `/admin` can use it until you
[protect it](#the-administration-itself).

The dashboard is at `/admin/`. It lists every entity with its number of
instances, the menu of every page lists them too, and each entity gets its
routes under its slug, which by default is the simple name of the class
starting with a lowercase letter:

* `/admin/article` browses the instances, page by page
* `/admin/article/add` adds one
* `/admin/article/edit/{id}` edits one
* `/admin/article/delete/{id}` shows what will be deleted and asks first
* `/admin/article/move/{id}/up` and `/down` move one, for ordered entities
* `/admin/article/action/{name}/{id}` performs a [custom action](#custom-actions)

## What a bean needs

A bean that you administer needs to support validation, since that's how a
submitted value that can't be read gets reported. It either extends
`Validation` or `MetaData`, has a metadata class merged into it, or implements
`Validated` itself.

It also needs a constructor without arguments, and an identifier, which is an
`int` or `Integer` property that can be read and written, that the database
stores and that the administration assigns itself. That's the property with the `identifier` constraint, or `id`
when no property has one.

Other constraints are optional, but without them the administration only knows
the properties of the bean and uses its defaults for everything else.

RIFE2 checks the bean, its constraints and its options when you register an
entity, so registering it with a mistake throws an exception when the site
starts instead of on the first request. Registering a bean that doesn't
validate throws an `UnvalidatedBeanException`, for instance, and a bean without
a constructor without arguments an `InstanceCreationException`.

## The constraints drive everything

There's no configuration format to learn, the administration reads the same
[constraints](Constraints) as the rest of RIFE2:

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

The forms are generated from those constraints:

* `inList` and an enum give a select.
* A boolean gives a checkbox, and a `Boolean` that can be null gives a choice
  of three instead.
* A number gives a number field, with `min` and `max` from `rangeBegin` and
  `rangeEnd`, and steps of `0.01` from a `scale` of 2. Its `precision` counts
  digits, so the sign and the decimal point don't count against it.
* A text gives a text field with `maxLength` as its `maxlength`, or a textarea
  when `maxLength` is above 255 or isn't set, and when the text already has
  several lines. Give a short text a `maxLength`. `email` and `url` give fields
  of that type.
* A date whose `format` is exactly `yyyy-MM-dd`, `HH:mm` or
  `yyyy-MM-dd'T'HH:mm` gets the date, time or date and time control of the
  browser, since that's the text those controls submit. A `LocalDate` gets the
  date control without a `format` too. Any other date without a
  `format` gets a text field that holds it exactly, like
  `20261210155934996-0500`, so saving the form loses nothing, but it's hard
  to edit. Give a date that's entered a `format`.
* `notNull` marks the field as required, and `defaultValue` fills in the field
  of the add form.

A field and its column are labelled with the `name` constraint of their
property,
`new ConstrainedProperty("title").name("Headline")`, or otherwise with the name
of the property split into words, so `publishAt` reads "Publish At".

A submission is validated exactly like your own forms. When it doesn't
validate, the form comes back with what you entered and the errors marked.
Each message says what the value has to be, like "Code has to be between 2 and
4 characters long." or "Rating has to be between 1 and 5.", and the summary at
the top lists them in the order of the fields. A uniqueness of several
properties together is reported once, as "Book and Title are already taken
together.".

Properties that are `editable(false)` are left out of the forms. Only the
properties that a form shows are ever filled in from a submission, so a forged
request can't change the others. Registering an entity with a property that
has to hold a value but that no form enters throws a `MandatoryPropertyWithoutFieldException`.

Above its fields, the edit form shows the listed properties that it doesn't
enter, like the status of an order or the list that an instance belongs to, so
that you still see which instance you're editing. [More details](#more-details)
adds others.

## Browsing

The browse page shows the properties that are `listed(true)`, in the order of
their `position`, formatted with their `format`. A date without a `format`
shows like `2026-12-10 15:59`, a day like `2026-12-10` and a time like
`15:59`, in the list, its cards and the details. When no property is listed,
it shows every property that the database stores, apart from the ordinal and
the files. An
entity without a manual order is shown in the order that `sortBy` sets, or
otherwise in the `defaultOrder` of its `ConstrainedBean`, until you sort a
column. Without either, it's shown in the order of its identifier.

When the table shows a column of text, or `searchAlso` names a property, the
page has a search box. A search looks for what you type in those properties,
regardless of case, and `%` and `_`
are just characters. A text value with a label is found by its label, like the
table shows it. Above the table, the page says how many instances there are,
or how many the search and the filters found, with a link back to all of them.

You sort by clicking the header of a column that the database stores, and
clicking it again reverses the order. The search, the filters, the sort and
the page are part of the URL, as `crudSearch`, `crudFilter.` followed by the
name of a property, `crudSort`, `crudDir=desc` and `crudOffset`. You can
bookmark them or link to them, from the overview for instance, through
`getBrowseRoute`, see [The administration itself](#the-administration-itself).
They're kept
while you page through the results and when you come back from an operation. A sort in the URL on a property that
the table doesn't show is ignored.

A page that searches, filters or sorts doesn't show the move buttons, since a
move exchanges an instance with the one next to it in its list, which such a
page may not show. A sorted page of an ordered entity has a link back to the
manual order.

[The list](#the-list) shows how an entity can open in another order, search
more properties, offer filters and make room on smaller screens.

After an operation, the next page says what happened and names the instance by
the first text that its row shows, like `Article "Hypermedia" has been
deleted.`, or by its identifier when the row shows no text.

## What it doesn't show

Some properties can't be shown in a table cell or entered in a form field, so
they're left out of every page:

* the content of a file that isn't saved in a `byte[]`, unless a file store
  keeps it, see [Files](#files)
* a property that holds several values

A collection of the instances that point back at this one isn't a field or a
column either, but it's listed below the edit form.

A relationship to one other instance through an `int` property holds its
identifier. When the bean it refers to is also in the administration, the
property shows the name of that instance, the way its own pages name it,
with a link to its edit page when you can edit it there. A form picks the
instance by its name from a select, which offers None when the property can
hold `null` and isn't `notNull`, and asks to choose one otherwise. Such a
column isn't sorted on, since it shows names while it stores identifiers, and
a search doesn't look for those names. The
names also show to a user whose role doesn't reach that entity, so that they
can pick one, without the link:

```java
public class Article extends MetaData {
    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("categoryId").name("Category")
            .manyToOne(Category.class, "id").listed(true));
    }
    // ...
}

var admin = new CrudAdmin(datasource)
    .entity(Category.class)
    .entity(Article.class);
```

`install()` creates the tables in the order of the entities, so an entity
comes after the ones it refers to.

A property that holds the other instance itself, with `manyToOne()` on a
property of that bean's type, is shown and picked the same way. A form
only stores which instance it points at, never the content of that
instance. Its column isn't sorted on, even when it shows a number:

```java
public class Email extends MetaData {
    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("friend").manyToOne().listed(true));
    }

    public void setFriend(Friend friend) { friend_ = friend; }
    public Friend getFriend() { return friend_; }
    // ...
}
```

The edit page of an instance lists the instances that point at it below the
form, and so does the confirmation of its deletion. There's a list for each
property that points at it, titled "Books with this Author" or "Books with
this Reviewer", which names the first 20 by name, with a link to the ones
you can edit, and says how many more there are. A list only shows when you
can see the entity that points. A collection declared with
`manyToOneAssociation()` is listed the same way, by identifier, when its
instances aren't in the administration. When they are, the list for the
property that points back already shows them.

On the edit page, "Show all" opens the list of those instances, filtered on
the one you're editing, with its name above the table and a link that removes
the filter. The add link next to it opens the form with that instance already
chosen. You can still choose another one, and saving goes back to the list,
filtered on the instance that you chose. The add link also shows when nothing
points at the instance yet, and it's left out when the other entity isn't
`addable` or when its add form doesn't enter the relationship.

A relationship to a bean that isn't in the administration, or to another
column than its identifier, shows and is entered as the number it holds. A
number that no row has is refused with "There's no Category with that
value.", and the foreign key that `install()` creates for it keeps you from
deleting a row that others still point to, which is reported as a message
instead of an error page. When the row that's deleted declares a collection
of them with `manyToOneAssociation()`, the deletion goes ahead and they no
longer point at anything. That changes those instances, so while one of
them is an instance you can't edit, the row isn't deleted and the message
names them. An instance is one you can't edit when no entity of its table
lets you, because each needs a role you don't have or has an `editable`
condition that refuses it. With a `readOnly()` entity, that's any instance
of it, so a row that it points at can't be deleted from the administration. The
message names the ones of an entity you can see, and only counts the others.
Instances in a table that no entity of the administration shows aren't
checked. Neither are the rows that the database changes itself, when a
`manyToOne()` gives its foreign key an `onDelete` action such as
`CreateTable.SET_NULL` or `CreateTable.CASCADE`.

A relationship to several instances, with `manyToMany()` on a `Collection`,
`List` or `Set` of another bean, is picked with a checkbox for each instance
of that bean, by its name and in the order of those names. The other side,
declared with `manyToManyAssociation()`, is picked the same way, so you can
tick the tags of an article on the article's page and the articles of a tag
on the tag's page. A form only stores which instances it holds, never their
content. Unticking every checkbox clears them, while a submission that
didn't show the field, like a script that posts the other fields, leaves
them as they are:

```java
public class Article extends MetaData {
    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("tags").manyToMany().listed(true));
    }

    public void setTags(List<Tag> tags) { tags_ = tags; }
    public List<Tag> getTags() { return tags_; }
    // ...
}

public class Tag extends MetaData {
    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("name").listed(true));
        addConstraint(new ConstrainedProperty("articles").manyToManyAssociation());
    }
    // ...
}

var admin = new CrudAdmin(datasource)
    .entity(Tag.class)
    .entity(Article.class);
```

A link changes the instances at both of its ends, so a checkbox can only be
changed when you may also edit the instance it stands for. When that
instance's entity needs a role you don't have, or its `editable` condition
refuses it, the checkbox shows whether they're linked but is disabled, and
saving keeps that link as it is. Deleting an instance removes its links
too, so its delete page names them, listed or not, and an instance that's
linked to one you can't change isn't deleted.
The administration only knows the links that a bean declares itself, so
when a join table removes its rows along with the instance, through
`CreateTable.CASCADE`, declare the relationship on both beans. A link to an
instance that nobody may edit, like one of a `readOnly()` entity, can't be
removed from the administration either: change it from your own code.

Such a property is only in the list when it's marked `listed`, and then
shows the names of what it holds, separated by commas, with a link to the
ones you can edit. A page names the first 20 and says how many more there
are. Its column isn't sorted on or searched. The checkboxes
need the bean they pick from to be in the administration: without it, the
form leaves the field out and keeps what the instance holds, and the list
shows their identifiers. The table that joins the two is created with the
side that declares `manyToMany()`, so that entity comes after the other one,
like an entity that refers to another.

When it starts, the administration logs which properties it leaves out and
why:

```
The administration of 'com.example.Article' doesn't show or enter:
  avatar : the content of a file is saved in a byte[], unless a file store keeps it somewhere else
  aliases : a property that holds several values needs a control that enters them
```

`CrudEntity.getUndisplayableProperties()` gives you the same properties, each
with the reason it isn't shown, as well as the collections of the instances
that point back.

## Files

A property with a `file` constraint is entered through a file field. When it
holds a `byte[]`, the file is stored in its own column:

```java
public class Model extends MetaData {
    private byte[] preview_;

    public void activateMetaData() {
        addConstraint(new ConstrainedProperty("preview").file(true));
    }
    // ...
}
```

The edit page says how large the stored file is, with a link that downloads
it. A file that's chosen replaces the stored one, and leaving the field empty
keeps it. A property that isn't `notNull` also has a checkbox that removes the
stored file. A `notNull` file only has to be chosen when an instance is added.
A browser doesn't keep a chosen file when a form is refused and shown again,
so a file field that had a file chosen then says to choose it again, unless
the field has an error of its own that already says what's wrong with it.

`fileTypes` sets the types of file that the file picker offers, like
`.fileTypes("preview", "image/png", "image/jpeg")`. Anyone can still send
another file, so this doesn't replace checking what's received.

A file that's `listed` has a column in the list with a link that downloads
it, and whoever sees the list can download it, even when the instance can't
be edited, like on a `readOnly` entity. The details before a deletion or an
action have the same link, and so do the details above the edit form when the
form doesn't enter the file. A file that isn't listed is only
downloaded from the edit page, for an instance that you can edit. A listed
file can't have a `column` renderer, and the list can't be sorted or searched
by it.

A download is sent as an attachment, named after the entity, the instance and
the property, like `model-3-preview`, with the type `application/octet-stream`.
A property with a `mimeType` constraint has no column of its own, since the
[content management framework](Content-Management-Framework) stores its
content. The administration doesn't show or enter it, and says so in the log
when it starts. An edit leaves the content alone, and deleting an instance
deletes its content too, from the datasource of the administration and the
`repository` of the property. An entity with its own `table` can share the
location of its content with another entity, so that content isn't deleted.
Delete it in an `afterDelete` hook, as well as content that you store anywhere
else.

The list only asks the database which rows hold a file, without reading its
content. The selects, the names and the lists of the instances that point at
one don't read it either. Only the
pages of a single instance read it: its edit and delete pages, its row pages,
its actions and a move. So a condition like `editable` or `movable` gets an
instance without the content of its files from the list, and a whole one on
the pages of that instance. An instance that holds another one as a bean, through
`manyToOne` or `manyToMany`, can still read all of that one, files included,
since the query manager loads such a bean whole. Hold its identifier in an
`int` property instead to avoid that.

`RifeConfig.engine().setFileUploadSizeLimit` limits the size of an upload,
which is 2 MiB by default. A larger file is refused with a message that says
the limit. All the files of a form can be ten times that together, and
`setFileUploadTotalSizeLimit` changes it. A form that goes over that is answered
with a plain 413. The administration can also have
[its own limits](Elements#settings-for-a-site-or-a-group), with
`uploads(u -> u.sizeLimit(...))` on the `CrudAdmin`. The `maxLength` of a file in a `byte[]` limits its size in bytes
below that, like `maxLength(500_000)` for half a megabyte. The uploaded file is deleted when the request ends, and that's so for
every file uploaded to a page of the administration, your own pages and
actions included.

### Keeping files somewhere else

The whole file is held in memory while it's stored in its column and while
it's downloaded, so keep large files somewhere else, like on disk, with a file
store. The property then holds what the row keeps of the file, like its type
or where it was stored, and a file is stored for an instance when the property
isn't `null`, so it has to be saved in the database and can't be a primitive
type like `long`. The browser says which type a file has, so only keep a type
that's safe to serve again:

```java
.entity(Preset.class, e -> e
    .fileTypes("recording", "audio/mpeg", "audio/wav")
    .fileStore("recording", new CrudFileStore<>() {
        public String check(Context c, Preset preset, UploadedFile file) {
            var type = file.getContentType();
            if (!"audio/mpeg".equals(type) && !"audio/wav".equals(type)) {
                return "A recording has to be an MP3 or a WAV file.";
            }
            if (file.getFile().length() > 8 * 1024 * 1024) {
                return "A recording can be 8 MB at most.";
            }
            preset.setRecording(type);
            return null;
        }

        public void store(Context c, Preset preset, UploadedFile file) throws IOException {
            demos.write(preset.getId(), file.getFile());
        }

        public void download(Context c, Preset preset) {
            c.redirect("/presets/" + preset.getSlug() + "/demo");
        }

        public void remove(Context c, Preset preset) throws IOException {
            demos.delete(preset.getId());
        }
    }))
```

The edit page then offers the same Download link and Remove checkbox as for a
file in a `byte[]`, a listed column the same Download link, and each method
runs at its own moment:

* `check` runs when a file was chosen, while the form is read, before the
  `prepare` hooks and the validation. It sets what the row keeps of the file,
  or returns a message that the form shows on the file field to refuse it.
  It stores nothing, since the submission can still be refused afterwards. What
  it sets on a property that the form doesn't enter, like a waveform worked out
  from a recording, is kept as well, also on an edit. When it leaves the
  property `null`, nothing would point at the file, so it isn't stored.
* `store` runs last inside the transaction, once the row is written and the
  `afterAdd` or `afterUpdate` hooks have run, so an instance that's added
  already has its identifier. When it throws, the whole submission is taken
  back and the form says that the file couldn't be stored. The commit can
  still fail after it, and so can the store of another file of the same form.
  That leaves an added file without its row, and a file that replaced another
  one in place stays replaced. A transaction that your own code opened around
  the request is rolled back too. The instance that `store` gets is the row as
  it was written, read again after the hooks, so a property that isn't saved
  holds nothing there, and what `store` changes on it isn't saved.
* `download` runs once the administration has checked that the user may
  download the file. It writes the file itself or redirects to where your site
  serves it. A file that somebody uploaded can hold a script, so send it as an
  attachment unless your site knows that it's safe to show.
* `remove` runs once the transaction has committed, when the instance was
  deleted or an edit left the property without a value, because the file was
  removed on the edit page or a `check` or a hook cleared it. It gets the
  instance as it was stored before. A `remove` that throws is logged, and the next page says
  that the operation succeeded but that the work after it failed. When your
  own code opened a transaction around the request, `remove` and `replaced`
  run before it commits. After an edit, the row is held while `remove` runs,
  so another edit that stores a file for the same instance waits for it, like
  everything else that changes the row, or its list when the entity is
  ordered. A database only waits for so long before it refuses the other
  change, so leave slow work to something that runs later. When another edit
  already stored a file by then, `remove` isn't called. `replaced` is called
  instead when the row keeps something else of that new file.

A store that keeps each file under the same name, like the identifier above,
replaces a file in place and has nothing more to do. One that gives every file
a new name, like a key in a bucket, lets go of the previous file in `replaced`,
which runs once the transaction has committed when an edit stored a new file
and the row keeps something else of it than before:

```java
public void replaced(Context c, Preset previous, Preset preset) throws IOException {
    bucket.delete(previous.getRecording());
}
```

A `replaced` that throws is reported like a `remove` that throws. The uploaded
file is deleted when the request ends, so `store` copies or moves it.

### Showing a stored file

The edit page says which file is stored, and `showFile` shows something else
there, like an image or a player for a recording, both for a file in a
`byte[]` and for one in a file store. The Download link and the Remove checkbox
stay. It returns a `CrudCell`, like a [column renderer](#rendering-a-column),
so a template can provide the markup:

```java
.showFile("recording", (c, preset, downloadUrl) -> {
    var t = c.template("admin.recording");
    t.setValueEncoded("src", downloadUrl);
    if (preset.hasWaveform()) {
        t.setBlock("waveform", "waveform:drawn");
    }
    return CrudCell.html(t);
})
```

```html
<audio controls src="{{v src/}}"></audio>
<!--v waveform--><!--/v-->
<!--b waveform:drawn--><p>The waveform is drawn.</p><!--/b-->
```

Returning `null` shows what the page says by default. A file in a `byte[]` is
downloaded as an attachment of the type `application/octet-stream`, which a
browser may not show or play, so an image or a player needs a file store that
sends the file with its own type.

An edit only changes a file when one was chosen or removed. A file that
somebody replaced in the meantime is kept, and isn't reported as a change made
at the same time.

## Manual ordering

A property with `ordinal(true)` gives the entity move buttons, and the browse
page shows the instances in that order. A new instance goes to the end of its
list.

The ordinal has to be an `int`, or an `Integer` that is `notNull(true)`.

An ordinal can also be restricted to another property:

```java
addConstraint(new ConstrainedProperty("ordinal").ordinal(true, "categoryId"));
```

The articles of category `12` are then one list and the articles of category
`35` another, each with its own order. The property that names the list has to
be a whole number that can't be null either. You choose it when you add an
instance, and the edit form leaves it out, so an instance stays in the list it
was added to.

Operations on the same list wait for each other, so additions and moves that
happen at the same time can't give two instances the same place. Between two
applications that share a database, that relies on the unique constraint that
`install()` puts on the ordinal, see
[Creating the database structure](#creating-the-database-structure).

## Tailoring an entity

The lambda of `entity()` receives the options of that entity:

```java
.entity(Article.class, e -> e
    .slug("articles")
    .label("Article").labelPlural("Articles")
    .table("press_articles")
    .pageSize(10)
    .role("editors")
    .deletable((c, article) -> !article.isPublished()))
```

* `slug` changes the part of the URL, and can only hold letters, digits,
  hyphens and underscores.
* `label` and `labelPlural` change what the pages call the entity. The label
  is the simple name of the class by default, and the plural adds an "s".
* `table` stores the entity in another table than the one the query manager
  derives, which also lets you administer the same class in several tables. A
  class named after a word that SQL reserves, like `Order`, needs one.
* `pageSize` is the number of instances on a page of the browse table, 20 by
  default.
* `role` only shows the entity to users with that role, and shows everybody
  else a "Not allowed" page, even when they type the URL. The role comes from the
  `RoleUserIdentity` that an authentication element in front of the
  administration puts on the request, so without one, nobody reaches an entity
  with a role. A user who can't reach any entity sees an overview that says
  so.
* `deletable` decides which instances get a delete button.
* `editable` does the same for the edit button and the edit form.
* `addable(false)` removes the add button and refuses the add form, and
  `movable(false)` removes the move buttons of an ordered entity.
* `movable((c, item) -> ...)` keeps the instances that it refuses in their
  place. A move exchanges an instance with its neighbour, so an instance that the condition refuses has no move buttons, and its neighbours have none that would move
  them past it.
* `readOnly()` combines all four, so nothing can be added, edited, deleted or
  moved, while the custom actions of the entity stay. An entity that nothing
  is added to doesn't need a field for every property that an addition would
  have to fill in.

Every condition is checked again when the operation is submitted, on the
instance as it's stored then, so a forged request can't do what the page
refused. For a move, that covers both instances. A condition receives the
context of the request with the instance, so it can depend on who is asking:

```java
.entity(Article.class, e -> e
    .deletable((c, article) -> config.identityAttribute(c).getAttributes().isInRole("chief")))
```

You can also create the options separately, in their own class for instance:

```java
.entity(Article.class, new CrudEntityOptions<Article>()
    .pageSize(10)
    .deletable((c, article) -> !article.isPublished()))
```

You can't change the options anymore once the entity is registered.

### The list

These options change how the browse table of an entity works, here for one
without a manual order:

```java
.entity(Comment.class, e -> e
    .sortByDescending("posted")
    .searchAlso("body")
    .filterBy("status", "flagged")
    .secondaryColumns("email", "posted"))
```

* `sortBy` and `sortByDescending` set the order that the list opens in, here
  newest first, until somebody clicks a column header. The property has to be
  stored, but it doesn't have to be listed, and sorting by a file throws an
  `UndisplayablePropertyException`. An entity with a manual order
  always opens in that order, so registering one with these throws a
  `SortByOrderedEntityException`. A new row may not be on the first page then,
  so a test that looks for one finds it through a search or a filter.
* `searchAlso` makes a search look through text properties that the table
  doesn't show, like the body of a comment, as well as through the text
  columns that it does show. Searching a property that isn't text throws an
  `InvalidPropertyTypeException`.
* `filterBy` puts a row of links above the table for a boolean, an enum or a
  property with an `inList` constraint, one for each value and one for all of
  them, with the labels from `valueLabels`. A filter is part of the URL as
  `crudFilter.` followed by the name of the property, and it works together
  with the search, the sort and the other filters. A property that refers to
  an instance of another entity in the administration gets a select with the
  names of those instances instead of links. Every view of the list reads all
  of them for that select, so don't offer it for an entity with a great many
  instances. The names also show to a user whose role doesn't reach that
  entity. Filtering on any other
  property throws an `InvalidPropertyTypeException`.
* `secondaryColumns` marks columns as less important. The table hides them between
  the width of a phone and 64rem, and the cards on a phone and the details of
  an instance still show them. Marking a column that the table doesn't show
  throws an `UnlistedColumnException`.

The number of instances on a page is `pageSize`, see above.

A list without any instances says "Nothing here yet.". `empty` replaces that
with what will be there and how it gets there, as text:

```java
.entity(Report.class, e -> e
    .empty("When a visitor reports a model, it shows here."))
```

### Choices from code

`choices` offers the values of a property in a select when they come from
somewhere else than its constraints, like another table or a service:

```java
.entity(Discount.class, e -> e
    .choices("sku", c -> products.namesBySku()))
```

It returns a map with a label for each value, and it's called at most once for
each request that needs it. The select offers the labels in the order of the
map, so use a `LinkedHashMap` when that matters. The table, the details and the
hints about changes made at the same time show the labels too, a search finds
a text value by its label, and sorting uses the stored values.

A submitted value has to be one of the choices. A stored value that isn't
offered anymore is kept until somebody chooses another one.

The property has to hold text or a whole number, be entered by a form, and not
have its values fixed by an enum or an `inList` constraint. This is also how a
relationship that goes by a text column is entered, like one to the `sku` of a
product.

### Naming the values

The values of an `inList` property or an enum are shown as they're stored, and
`valueLabels` gives them names:

```java
.entity(Article.class, e -> e
    .valueLabels("status", Map.of("draft", "In progress", "published", "On the site")))
```

The select of the field shows the labels and still submits the values, and the
table, the details and the hints about changes made at the same time show the
labels too. The labels of an enum go by the names of its constants. A value
without a label shows as it is, a search finds a text value by its label, and
sorting uses the stored values. Registering labels for a property whose values aren't fixed, or for a
value that it can't hold, throws an `InvalidValueLabelsException`.

### Help for a field

`help` adds a line underneath a field that says what its value means:

```java
.entity(Article.class, e -> e
    .help("title", "This is what readers see first, in lists and in search results."))
```

The help is text, not markup, in an element with the `crud-help` class. Help
for a property that no form enters, like the identifier or the ordinal, is
refused.

### Sections

`section` groups properties in a titled box, so that a long form reads better:

```java
.entity(Article.class, e -> e
    .section("Content", "title", "body")
    .section("Publication", "status", "featured"))
```

The sections appear in the order you declare them, with their properties in the
order you list them, and the properties that no section lists stay at the top.
A property can only be in one section, and it has to be one that a form
enters.

### More details

Above the edit form, and on the pages that ask before a deletion or an action,
the details of an instance show what its row shows. `details` adds more
properties after those, like ones the table has no room for:

```java
.entity(Comment.class, e -> e
    .details("ipAddress", "userAgent"))
```

The details above the edit form leave out the ones that it enters itself. A
`column` renderer also applies to a property that only the details show. A
property that the administration can't show, like a list, throws an
`UndisplayablePropertyException`, and so does a file, which is listed to show
it.

A long text, like a licence, shows its first three lines with a Show all
button, which opens all of it over the page. Escape, the Close button or a
click outside closes it again. A text is long when it has more than 300
characters or more than 4 line breaks, as the details show it. Its whole text
is in the page twice then, once for each. A shorter value that's still tall,
like the markup of a renderer, scrolls in its own box.

### Rendering a column

A column of the browse table shows the value of its property, with its label
when it has one, and `column` lets you show something else:

```java
.entity(Article.class, e -> e
    .column("status", (c, article, value) -> CrudCell.badge(value, article.getStatus())))
```

The renderer receives the context of the request, the instance and the value as
the cell would show it, which is its label when it has one, Yes or No for a
boolean, and the name of the instance that a reference leads to. It returns a
`CrudCell`, or `null` to show that value, so it can change only the rows it
cares about:

* `CrudCell.text` shows text, encoded like the value.
* `CrudCell.badge` shows the text as a small marker. Its optional second
  argument becomes part of its class, so a draft gets
  `<span class="crud-badge crud-badge-draft">` for your stylesheet to color.
  That argument can only hold letters, digits, hyphens and underscores, and
  anything else makes the browse page fail. Use a value of the instance there
  only when its constraints keep it to such names, like the `inList` of a
  status.
* `CrudCell.html` writes markup into the cell, from a template or from a
  string.

A template keeps the markup out of your code. It's processed like printing it
would, so its `route:` tags lead to the routes of your site, and the values
that you set with `setValueEncoded` are encoded:

```java
.column("email", (c, agent, value) -> {
    var t = c.template("admin.email");
    t.setValueEncoded("email", value);
    return CrudCell.html(t);
})
```

```html
<a href="mailto:{{v email/}}"><!--v email/--></a>
```

A string is written into the cell as it is, so you have to encode the values of
the instance yourself, for instance with `StringUtils.encodeHtml`.

A row is named by its first text column in its buttons for screen readers, in
the messages about it and in the titles of its pages. A cell of markup isn't
used as a name, so give `CrudCell.html` the text that the cell reads as when it
should, like for a link around a name. The context builds the URL of a route of
your site, so the link follows the context path:

```java
.column("name", (c, model, value) -> {
    var t = c.template("admin.model");
    t.setValueEncoded("url", c.urlFor(modelPage).pathInfo(model.getSlug()));
    t.setValueEncoded("name", value);
    return CrudCell.html(t, value);
})
```

```html
<a href="{{v url/}}"><!--v name/--></a>
```

A `route:` tag in such a template starts from the administration, so a route
of your site is named with a dot in front of it, like `{{v route:.modelPage/}}`.

The header and the position of the column stay what the constraints made them.
The rendered value also shows on the page that asks before a deletion or an
action, and above the edit form. Registering a renderer for a property that
neither the table nor the `details` show throws an `UnlistedColumnException`.

## Changes made at the same time

An edit form remembers what its fields held when it was shown. When somebody
else saved the same instance after that, your save doesn't overwrite their
change. The form comes back with a message, and every field that differs shows
what is stored now. Saving again then overwrites it.

A file is only checked when the form chooses another one or removes it, since
leaving a file field empty keeps whichever file is stored. When somebody else
stored or removed that file in the meantime, the form comes back the same way,
and its file field says what's stored now. For a file store, this compares what
the row keeps of the file, so a store that keeps the same value for every file,
like its type, and writes it under the identifier can't tell one file from the
next. Keep a name or a version that changes with each file when that matters.
The field shows what the row keeps, like the name of the file. When that's
something nobody reads, like a fingerprint, give `crud.form.nowStoredInStore`
your own text, for instance `Now stored: another file`, and do the same for
`crud.file.stored` unless `showFile` shows the file, see
[Texts and Languages of the Admin Interface](CRUD-Texts).

This only covers the fields that the form enters, and a submission that
doesn't come from the form, like a script that posts the fields itself, isn't
checked.

Two saves submitted at the same moment are handled one after the other, so the
second one sees what the first one stored. For that, an update holds the list
of an ordered instance, and an update, a deletion and an action on an entity
without an order write one column of the row onto itself, so an update trigger
on the table runs for it.

An operation waits for the others on its list for 30 seconds at the most, and
then fails with an error. When the database refuses an
operation to break a deadlock, nothing is changed and you're asked to try
again. The administration never retries by itself.

## Hooks

When something has to happen during an operation, do it in a hook of the
entity:

* `prepare` is where you work out values from what was entered, before
  they're validated.
* A before hook can refuse the operation with a message for the user.
* An after hook runs inside the transaction of the operation, so throwing from
  it takes the whole operation back.
* An after commit hook runs once the operation is certain, for work outside
  the database.

```java
.entity(Article.class, e -> e
    .prepare((c, article) -> article.setSlug(slugOf(Objects.toString(article.getTitle(), ""))))
    .beforeAdd((c, article) -> article.isSpam() ? "This looks like spam." : null)
    .afterDelete((c, article) -> audit.deleted(c, article))
    .afterDeleteCommit((c, article) -> files.remove(article.getImage())))
```

[CRUD Hooks](CRUD-Hooks) describes every hook, what each one can count on,
and what applies to a bean with its own callbacks.

## Custom actions

An action adds your own button to every row of the browse table, and is
performed with a POST request like the generated operations:

```java
.entity(Article.class, e -> e
    .action("publish", "Publish", (c, article) -> {
        article.setStatus("published");
        manager.save(article);
        return "The article has been published.";
    }))
```

The handler stores the instance itself. The administration doesn't save it
afterwards. It returns the message to show, or `null` for none. It runs inside a
transaction, so throwing from it takes back what it stored. A handler that
writes its own response prints it and calls `c.respond()`, and the
administration leaves that response alone.

When the action can't be performed, the handler throws an
`ActionRefusedException`. Its message is shown as a warning, and what the
handler already stored is taken back:

```java
.action("ship", "Ship", (c, order) -> {
    if (stock.available(order) < order.getQuantity()) {
        throw new ActionRefusedException("There isn't enough stock to ship this order.");
    }
    order.setStatus("shipped");
    orders.save(order);
    return "The order has been shipped.";
})
```

In a fourth argument, you can limit an action to the instances it applies to
with `visibleWhen`, which is checked again when the action is performed, and
make it ask first with `confirm()`:

```java
.action("publish", "Publish", (c, article) -> {
    article.setStatus("published");
    manager.save(article);
    return "The article has been published.";
}, a -> a.visibleWhen((c, article) -> !"published".equals(article.getStatus())).confirm())
```

The page of an action is headed with its label and the instance it acts on,
like `Publish: Article "Spring"`, and so is the browser tab. With `title`, an
action gives its page a heading of its own, which can say what it does to the
instance. The heading is encoded, and `null` or a blank text keeps the default
one:

```java
.action("hide", "Hide it", (c, report) -> {
    catalog.hide(report.getItemId());
    return "The item has been hidden.";
}, a -> a.confirm().title((c, report) -> "Hide " + report.getItemName()))
```

The name of an action is part of its URL, like
`/admin/article/action/publish/12`, so it can only hold letters, digits,
hyphens and underscores. Opening that URL shows what the action will act on,
and only a POST performs it. An action that needs its own class can
extend `CrudAction` and be registered as an instance.
[CRUD Hooks](CRUD-Hooks#custom-actions-and-ordered-entities) says what a
handler can count on when the entity is ordered.

## Your own pages

When you have something to show, or your own form, add a page. The
administration shows it with its menu, messages and styles, and you provide
the title and the content:

```java
new CrudAdmin(datasource)
    .page("reports", "Reports", (c, page) -> page
        .content(reports(c)))
    .entity(Article.class, e -> e
        .page("stats", "Statistics", (c, page) -> page
            .content(stats(c)))
        .rowPage("history", "History", (c, page) -> page
            .title("History of " + page.instance().getTitle())
            .content(history(c, page.instance()))))
```

* `page` on the administration adds an entry to the menu, after the entities,
  at `/admin/reports`, so its name can't be the slug of an entity. `menuGroup`
  can put it in a group instead. It isn't restricted to a role, so check that
  in the handler when only some users may see it.
* `page` on an entity adds a button next to the add button, at
  `/admin/article/page/stats`, and keeps the role of the entity.
* `rowPage` adds a button to every row, at `/admin/article/page/history/12`,
  and `page.instance()` is the instance as it's stored. A condition before the
  handler decides which rows get the button, and the page refuses the other
  rows when their URL is typed.

To lead somewhere else from a row, like to the page of the instance on your
site, add a link instead. It's a plain link, so it can be opened in a new tab,
and a row that it returns `null` for doesn't get it:

```java
.rowLink("View", (c, article) -> article.isPublished() ? "/articles/" + encodeUrl(article.getSlug()) : null)
```

`rowLinkInNewTab` takes the same arguments and opens the link in a new tab, so
the list stays where it was. A link with a scheme other than `http`, `https`,
`mailto` or `tel` isn't shown, so a website that users stored themselves can't
run script from the list, like with `javascript:`.

The edit page of an instance shows the buttons of its row pages and row links
under its title, the same ones as its row in the list, so they're there
without going back to the list. They're decided by the instance as it's stored,
also while the page shows a submission that was refused. Since a row link shows on
both pages, start its URL with `/` or a scheme, or build it with `c.urlFor`: a
relative one leads somewhere else from each page.

The content is easiest to write with your own template:

```java
Template reports(Context c) {
    var t = c.template("reports");
    for (var report : reportsOfTheWeek()) {
        t.setValueEncoded("title", report.title());
        t.appendBlock("reports", "report");
    }
    return t;
}
```

The template has a block for each report:

```html
<ul class="reports"><!--v reports/--></ul>
<!--b report--><li><!--v title/--></li><!--/b-->
```

The template is processed like printing it would, once the handler is done,
so its `route:` tags lead to your routes, with a dot in front of the name of a
route of your site, like `{{v route:.reports/}}`. `content` also takes a
string, which is written into the page as it is, so encode what it shows, for
instance with `StringUtils.encodeHtml`.

A page answers both `GET` and `POST`, so it can show a form that posts to
`page.url()`, with `page.formInputs()` inside for the CSRF token. That URL keeps
the search, filters, sort and page of the list that the page was opened from, so it can
already have a query string:

```java
.page("note", "Note", (c, page) -> {
    if (c.method() == RequestMethod.POST) {
        notes.add(c.parameter("text"));
        page.flash("The note has been saved.");
        page.redirectToOverview();
    }
    var t = c.template("note");
    t.setValueEncoded("url", page.url());
    t.setValue("inputs", page.formInputs());
    page.content(t);
})
```

```html
<form method="post" action="{{v url/}}"><!--v inputs/--><input name="text"><button>Save</button></form>
```

`flash` and `warn` set the message of the next page that's shown, which is the
page itself unless the handler redirects. `redirectToBrowse` goes back to the
list of the entity that the page belongs to, and `redirectToOverview` to the
dashboard.

## Changing the way it looks

The administration serves its own stylesheet, so nothing has to be served
alongside it. Its colors, fonts and sizes are custom properties that you can
change from your own stylesheet:

```css
.crud-admin {
    --crud-accent: #7a3ea1;
    --crud-radius: 2px;
}
```

You add that stylesheet to the head of every page:

```java
group("/admin", new CrudAdmin(datasource)
    .head("<link rel=\"stylesheet\" href=\"/css/admin.css\">")
    .entity(Article.class));
```

[Styling the Admin Interface](CRUD-Styling) lists the custom properties and
the classes that mark every part of the pages, and explains how to serve your stylesheet from a route.

## Texts and languages

Every text of the administration has a key, and a resource bundle of your own
can reword any of them or translate them all:

```java
group("/admin", new CrudAdmin(datasource)
    .texts("com.example.AdminTexts")
    .locale(Context::locale)
    .entity(Article.class));
```

[Texts and Languages of the Admin Interface](CRUD-Texts) explains how, and
lists every key with its English text.

## The administration itself

These options apply to the whole administration:

```java
new CrudAdmin(datasource)
    .title("Backstage")
    .environment("staging")
    .link("Website", "https://example.com")
    .entity(Article.class)
```

`title` names the administration on every page, and `environment` shows the
name of the deployment in the header, so that staging can't be mistaken for
production. `link` adds a link to the header, apart from the menu, with a URL
or with a route of your site, like `link("Log out", logout)`, which follows the
context path that the site is deployed under. A route that only accepts POST,
like `post("/logout", ...)` in [Protected Routes](Protected-Routes), becomes a
button that submits a form with the CSRF token. On a narrow screen, the links
are on a row of their own under the title.

The menu is a column next to the page, and a Menu button opens it on a narrow
screen. It lists the overview, the entities in the order you added them, then
your pages. When the list gets long, `menuGroup` puts entries under a
heading, by the slug of an entity or the name of a page:

```java
new CrudAdmin(datasource)
    .entity(Author.class, e -> e.slug("authors"))
    .entity(Book.class, e -> e.slug("books"))
    .page("stats", "Statistics", handler)
    .menuGroup("Catalog", "authors", "books")
    .menuGroup("Reports", "stats")
```

The entries that aren't in a group come first, then each group in the order
you declared them. A group whose entries a user can't see isn't shown. An
entry can only be in one group, and a name that the administration doesn't
have is refused when it's set up.

The overview shows how many instances each entity has. `dashboard` adds your
own content above that, `dashboardAfter` adds it below, and `summary` adds a
line to the card of an entity:

```java
var admin = new CrudAdmin(datasource);
admin
    .dashboard(c -> "<p>" + reviews.pending() + " articles wait for a review, " +
        "<a href=\"" + encodeHtml(c.urlFor(admin.getBrowseRoute(Article.class))
            .param("crudFilter.status", "hidden").toString()) + "\">see the hidden ones</a>.</p>")
    .entity(Article.class, e -> e
        .filterBy("status")
        .summary(c -> articles.hidden() + " hidden"))
```

`getBrowseRoute` is the route of the list of an entity, so a link to it
follows the context path and the slug. A class that's registered more than once
is asked for by its slug instead, like `getBrowseRoute("archived")`. The route
exists once the administration is grouped. The administration is declared
before `dashboard` is called, as above, since a lambda in the chain that
creates it can't refer to it yet. `c.urlFor` gives a full address, like
`http://localhost/admin/article?crudFilter.status=hidden` in a test, so a test
compares the end of a link.

`dashboardTemplate` and `dashboardAfterTemplate` take a template instead,
which is processed like printing it would:

```java
.dashboardTemplate(c -> {
    var t = c.template("admin.reviews");
    t.setValueEncoded("pending", reviews.pending());
    return t;
})
```

```html
<p><!--v pending/--> articles wait for a review.</p>
```

They're all written for each request. The content of `dashboard` and
`dashboardAfter` is written into the page as it is, so encode what it shows,
and since everybody who can open the administration sees the overview, check
the roles yourself when only some users may see it. The summary is encoded.

`getEditRoute` is the route of the edit page of an entity in the same way,
with the identifier of the instance as its path info. An instance that can't be
edited, because its entity is read-only or its `editable` condition refuses it,
goes back to the list with a message that says so:

```java
c.urlFor(admin.getEditRoute(Article.class)).pathInfo(String.valueOf(article.getId()))
```

`getEntities()` gives you the registered entities, which is how you reach the
`CrudEntity` of one, to ask it for `getUndisplayableProperties()` for instance.

The messages that the next page shows are kept in the HTTP session, so the
administration creates one. The datasource has to support transactions, and
the first operation that stores something throws a
`TransactionsRequiredException` when it doesn't. The pages are in English
unless you give your own texts, see [Texts and languages](#texts-and-languages).

The administration doesn't do authentication or CSRF protection itself. You
add those in front of the group it's mounted in, like for your own routes, see
[Protected Routes](Protected-Routes) and [CSRF Protection](CSRF-Protection),
and use `role()` to divide the entities between the people who may reach them:

```java
public class Backstage extends Site {
    final MemorySessionValidator validator = new MemorySessionValidator();
    final AuthConfig config = new AuthConfig(validator);

    public void setup() {
        var admin = new CrudAdmin(datasource)
            .entity(Article.class, e -> e
                .role("editor")
                .afterUpdate((c, article) ->
                    audit.changed(config.identityAttribute(c).getLogin(), article)));

        group(new Router() {
            public void setup() {
                before(new Authenticated(config), new CsrfProtected(config));
                group("/admin", admin);
            }
        });
        // ... the login route and the users, as in Protected Routes
        config.landingRoute(admin.getDashboardRoute());
    }
}
```

`getDashboardRoute()` is the overview of the administration, which makes a
good landing route after logging in. It exists once the administration is
grouped, so ask for it after the `group` call. The address of the group
without its slash, like `/admin`, leads to the overview too.

Every operation of the administration is a form that changes something, so
when no `CsrfProtected` element precedes it, in the router it's grouped in or
in one of that router's parents, it logs a warning when the site starts. Add the
element before you add the group, since the administration looks for it while
it's being set up. When you protect it another way, you can ignore the
warning.

## Creating the database structure

`install()` creates the tables of every registered entity, and `remove()`
drops them:

```java
new CrudAdmin(datasource)
    .entity(Article.class)
    .install();
```

This is meant for development, while you're still writing the beans. An
application changes its schema with [database migrations](Database-Migrations)
instead. `install()` skips an entity whose table already exists, so you can
call it on every startup.

The table of an ordered entity gets a unique constraint on its ordinal,
together with the property that the ordinal is restricted to, when there is
one. A schema that you manage with migrations has to declare it too. On a restricted ordinal, it also keeps holding one list from touching the rows of the others.
