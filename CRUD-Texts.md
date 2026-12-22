Every text that a [CRUD administration](CRUD-Administration) shows can be
reworded or translated through the localization of RIFE2, with resource
bundles of your own.

> **NOTE:** the CRUD administration is available as of RIFE2 v1.11.

## Your own texts

The administration looks up each of its texts by a key. RIFE2 ships the English
texts in the `rife.crud.CrudTexts` bundle, and `texts` adds a bundle of yours
that is searched first:

```java
group("/admin", new CrudAdmin(datasource)
    .texts("com.example.AdminTexts")
    .entity(Article.class));
```

Your bundle only holds the texts that you change, every other key keeps its
English text:

```properties
# com/example/AdminTexts.properties
crud.file.download=Listen
crud.browse.empty=No articles have been written yet.
```

The bundle needs its base file, `AdminTexts.properties` here, even when it only
holds texts for other languages.

The labels, help texts, titles and empty texts that you give the administration
yourself are shown as you wrote them.

## Languages

A bundle for each language translates the administration: `AdminTexts_fr.properties`
for French, with `AdminTexts.properties` for the keys that it doesn't hold.
`locale` chooses the language of each request, for instance the one that a
user picked, or the one that the browser asks for:

```java
group("/admin", new CrudAdmin(datasource)
    .texts("com.example.AdminTexts")
    .locale(Context::locale)
    .entity(Article.class));
```

Without `locale`, or when it returns `null`, the default language of RIFE2 is
used. Like Java's own resource bundles, a language without a file of its own
falls back to the default language of the Java runtime before the base file, so
give the language of the base file a file of its own when the server runs in
another language.

The page says it's in the language of the file that your bundle found for the
request, and it's read from right to left for languages like Arabic or Hebrew.
The language of a text decides how a label is put in lowercase and how a number
is written inside it. A text that a language file leaves to the
base file is in the default language of RIFE2, and a text that your bundle
doesn't hold stays English, with English numbers.

## Writing a text

Every text follows the rules of `java.text.MessageFormat`:

* an apostrophe is written twice, as in `This can''t be undone.`;
* a value is written as `{0}`, and the tables below say what each value is;
* a count can choose its words, as in `{1,choice,1#instance|1<instances}`, and
  `{1,number,#}` writes it without grouping its digits.

A text is shown as plain text, so `<` or `&` show up as they are written.

A button of a row shows a short text, like `Edit`, and tells a screen reader
which row it's for with a longer one, like `Edit {0}`. Translate them together,
so that the longer text starts with what the button shows, since voice control
goes by the words on the button:

* `crud.browse.edit` and `crud.browse.editLabel`
* `crud.browse.delete` and `crud.browse.deleteLabel`
* `crud.file.download`, `crud.file.downloadLabel` and `crud.file.downloadRowLabel`
* `crud.file.remove` and `crud.file.removeLabel`
* `crud.details.showAll` and `crud.details.showAllLabel`

In the texts about an entity, `{0}` is its label, or its plural label, and `{1}`
is the same label in lowercase, for inside a sentence. An instance is named with
`crud.named`, like `Article "Hello"`.

Some things can't be expressed yet. A text can't change with the grammatical
gender of a label, and `choice` only tells one from many, which isn't enough
for the plurals of languages like Russian or Arabic. Writing such a text
without the count in a sentence, like `Characters: {1,number,#}`, keeps it
correct.

`CrudEntity.formattedValue`, which a renderer of your own can call, writes the
size of a file with the English texts.

The keys below won't be renamed or removed without a note in the release.

## Every page

| Key | English text |
|---|---|
| `crud.title` | `Administration` |

The title in the browser; `{0}` is what the page shows, `{1}` the title of the administration.

| Key | English text |
|---|---|
| `crud.pageTitle` | `{0} · {1}` |

No values.

| Key | English text |
|---|---|
| `crud.skip` | `Skip to content` |
| `crud.menu` | `Menu` |
| `crud.links` | `Links` |
| `crud.overview` | `Overview` |
| `crud.overview.empty` | `There''s nothing here for you to manage. The overview only shows what your roles give you access to.` |
| `crud.forbidden.title` | `Not allowed` |

`{0}` is the plural label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.forbidden.text` | `You don''t have access to the {0}.` |

## Naming an instance in a message

`{0}` is the label of the entity, `{1}` the value that names the instance, or its identifier, as text, and `{2}` the label in lowercase.

| Key | English text |
|---|---|
| `crud.named` | `{0} "{1}"` |
| `crud.named.identifier` | `{0} {1}` |

A name in a list of names, and what separates them.

| Key | English text |
|---|---|
| `crud.quoted` | `"{0}"` |
| `crud.list.separator` | `, ` |

`{0}` is the list, `{1}` how many more there are.

| Key | English text |
|---|---|
| `crud.list.andMore` | `{0} and {1,number,#} more` |

`{0}` is the label of the entity, `{1}` the identifier that was asked for, as text.

| Key | English text |
|---|---|
| `crud.gone` | `{0} {1} no longer exists.` |

## Values

| Key | English text |
|---|---|
| `crud.yes` | `Yes` |
| `crud.no` | `No` |
| `crud.size.bytes` | `{0,number,#} {0,choice,0#bytes\|1#byte\|1<bytes}` |

`{0}` is the size, already written as text.

| Key | English text |
|---|---|
| `crud.size.kB` | `{0} kB` |
| `crud.size.MB` | `{0} MB` |
| `crud.size.GB` | `{0} GB` |
| `crud.size.TB` | `{0} TB` |

## The list

`{0}` is the plural label of the entity, `{1}` how many there are, `{2}` the search.

| Key | English text |
|---|---|
| `crud.browse.count` | `{0}: {1,number,#}` |
| `crud.browse.countMatching` | `{0} matching ''{2}'': {1,number,#}` |

`{2}` is the filters.

| Key | English text |
|---|---|
| `crud.browse.countFiltered` | `{0} ({2}): {1,number,#}` |

`{2}` is the search, `{3}` the filters.

| Key | English text |
|---|---|
| `crud.browse.countMatchingFiltered` | `{0} matching ''{2}'' ({3}): {1,number,#}` |

One filter: `{0}` is the label of the property, `{1}` the value.

| Key | English text |
|---|---|
| `crud.browse.countFilter` | `{0}: {1}` |

No values.

| Key | English text |
|---|---|
| `crud.browse.empty` | `Nothing here yet.` |

`{0}` is the search.

| Key | English text |
|---|---|
| `crud.browse.noMatches` | `Nothing matches ''{0}''.` |

No values.

| Key | English text |
|---|---|
| `crud.browse.noFilterMatches` | `Nothing matches these filters.` |
| `crud.browse.filterAll` | `All` |

`{0}` is the label of the property.

| Key | English text |
|---|---|
| `crud.browse.filterBy` | `Filter by {0}` |

No values; the button next to the select of a filter.

| Key | English text |
|---|---|
| `crud.browse.filterApply` | `Filter` |

No values.

| Key | English text |
|---|---|
| `crud.browse.actions` | `Actions` |

`{0}` is the label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.browse.add` | `Add {0}` |

No values.

| Key | English text |
|---|---|
| `crud.browse.addFirst` | `Add the first one` |
| `crud.browse.showAll` | `Show all` |
| `crud.browse.manualOrder` | `Back to the manual order` |
| `crud.browse.search` | `Search` |

`{0}` is the plural label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.browse.searchLabel` | `Search {0}` |
| `crud.browse.pages` | `Pages` |

The links between the pages of the list, with arrows that point the way the text is read.

| Key | English text |
|---|---|
| `crud.browse.first` | `« First` |
| `crud.browse.previous` | `‹ Previous` |
| `crud.browse.next` | `Next ›` |
| `crud.browse.last` | `Last »` |

No values.

| Key | English text |
|---|---|
| `crud.browse.order` | `Order` |
| `crud.browse.edit` | `Edit` |
| `crud.browse.delete` | `Delete` |

What a button of a row says about the row it's for, where `{0}` is the name of the row.

| Key | English text |
|---|---|
| `crud.browse.moveUpLabel` | `Move {0} up` |
| `crud.browse.moveDownLabel` | `Move {0} down` |
| `crud.browse.editLabel` | `Edit {0}` |
| `crud.browse.deleteLabel` | `Delete {0}` |

`{0}` is the label of the page, link or action, `{1}` the name of the row.

| Key | English text |
|---|---|
| `crud.browse.rowActionLabel` | `{0} {1}` |
| `crud.browse.newTabLabel` | `{0} {1}, opens in a new tab` |

## The forms

| Key | English text |
|---|---|
| `crud.form.cancel` | `Cancel` |
| `crud.form.required` | `required` |
| `crud.form.none` | `None` |
| `crud.form.choose` | `Choose…` |
| `crud.form.picksNone` | `There''s nothing to pick from yet.` |

What is stored now, after a change made at the same time; `{0}` is the value.

| Key | English text |
|---|---|
| `crud.form.nowStored` | `Now stored: {0}` |

`{0}` is the size of a file kept in its own column.

| Key | English text |
|---|---|
| `crud.form.nowStoredFile` | `Now stored: a file of {0}` |

`{0}` is what a file store keeps in the property, such as the name of the file, or the size of the file when the property is a byte[].

| Key | English text |
|---|---|
| `crud.form.nowStoredInStore` | `Now stored: {0}` |

No values.

| Key | English text |
|---|---|
| `crud.form.nowStoredNothing` | `Now stored: nothing.` |

`{0}` is the label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.form.constrained` | `The database didn''t accept this {1}, a value of it is already used or isn''t allowed.` |

## Files

`{0}` is the label of the property, `{1}` the name of the row.

| Key | English text |
|---|---|
| `crud.file.download` | `Download` |
| `crud.file.downloadLabel` | `Download {0}` |
| `crud.file.downloadRowLabel` | `Download {0} of {1}` |
| `crud.file.remove` | `Remove the stored file` |
| `crud.file.removeLabel` | `Remove the stored file of {0}` |

No values.

| Key | English text |
|---|---|
| `crud.file.chooseAgain` | `The browser doesn''t keep a chosen file, so choose it again before saving.` |

`{0}` is what a file store keeps in the property, such as the name of the file, or the size of the file when the property is a byte[].

| Key | English text |
|---|---|
| `crud.file.stored` | `Stored: {0}` |

`{0}` is the size of a file kept in its own column.

| Key | English text |
|---|---|
| `crud.file.storedSize` | `A file of {0} is stored.` |

`{0}` names the instance, `{1}` is the label of the property.

| Key | English text |
|---|---|
| `crud.file.none` | `{0} has no file stored in {1}.` |

## The details of an instance

`{0}` is the label of the property, or the title of the list that a link shows all of.

| Key | English text |
|---|---|
| `crud.details.showAll` | `Show all` |
| `crud.details.showAllLabel` | `Show all of {0}` |
| `crud.details.close` | `Close` |

`{0}` is the plural label of the other entity, `{1}` the label of its property, `{2}` and `{3}` the same labels in lowercase.

| Key | English text |
|---|---|
| `crud.related.title` | `{0} with this {1}` |

`{0}` is how many more there are.

| Key | English text |
|---|---|
| `crud.related.more` | `and {0,number,#} more` |

## Adding

In the texts about an entity, `{0}` is its label and `{1}` the same label in lowercase, for inside a sentence.

| Key | English text |
|---|---|
| `crud.add.title` | `Add {0}` |
| `crud.add.submit` | `Add` |

`{0}` is the plural label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.add.notAllowed` | `{0} can''t be added.` |

`{0}` is the label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.add.failed` | `This {0} hasn''t been added.` |
| `crud.add.conflict` | `Something else was changed at the same time and this {1} hasn''t been added, submit it again.` |
| `crud.add.constrainedAgain` | `The database didn''t accept this {1}, a value of it is already used or isn''t allowed, submit it again.` |

`{0}` is the label of the file, `{1}` and `{2}` those of the entity.

| Key | English text |
|---|---|
| `crud.add.fileNotStored` | `{0} couldn''t be stored, so this {2} hasn''t been added.` |

`{0}` names the instance.

| Key | English text |
|---|---|
| `crud.add.done` | `{0} has been added.` |
| `crud.add.doneFailedAfter` | `{0} has been added, but the work that follows it failed.` |

## Editing

`{0}` names the instance.

| Key | English text |
|---|---|
| `crud.edit.title` | `Edit {0}` |
| `crud.edit.submit` | `Save` |
| `crud.edit.notAllowed` | `{0} can''t be edited.` |
| `crud.edit.failed` | `{0} hasn''t been updated.` |
| `crud.edit.moved` | `{0} was moved at the same time and hasn''t been updated, try again.` |
| `crud.edit.done` | `{0} has been updated.` |
| `crud.edit.doneFailedAfter` | `{0} has been updated, but the work that follows it failed.` |

`{0}` is the label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.edit.conflict` | `This {0} was changed at the same time and hasn''t been updated, submit it again.` |
| `crud.edit.changedMeanwhile` | `This {0} was changed while you were editing it. Each field that differs shows what is stored now, and saving again overwrites it.` |

`{0}` is the label of the file, `{1}` and `{2}` those of the entity.

| Key | English text |
|---|---|
| `crud.edit.fileNotStored` | `{0} couldn''t be stored, so this {2} hasn''t been updated.` |

## Deleting

`{0}` names the instance.

| Key | English text |
|---|---|
| `crud.delete.title` | `Delete {0}` |
| `crud.delete.warning` | `This can''t be undone.` |
| `crud.delete.confirm` | `Delete` |
| `crud.delete.notAllowed` | `{0} can''t be deleted.` |
| `crud.delete.failed` | `{0} hasn''t been deleted.` |
| `crud.delete.conflict` | `{0} was changed at the same time and hasn''t been deleted, try again.` |
| `crud.delete.constrained` | `{0} can''t be deleted, since a constraint in the database doesn''t allow it.` |
| `crud.delete.done` | `{0} has been deleted.` |
| `crud.delete.doneFailedAfter` | `{0} has been deleted, but the work that follows it failed.` |

`{1}` is how many instances, or the list of their names.

| Key | English text |
|---|---|
| `crud.delete.lockedCount` | `{0} can''t be deleted, since it''s linked to {1,number,#} {1,choice,1#instance\|1<instances} you can''t change.` |
| `crud.delete.locked` | `{0} can''t be deleted, since it''s linked to {1}, which you can''t change.` |

## Moving

`{0}` is the plural label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.move.notAllowed` | `{0} can''t be moved.` |

`{0}` is the label of the entity, `{1}` the same label in lowercase.

| Key | English text |
|---|---|
| `crud.move.conflict` | `This {0} was changed at the same time and hasn''t been moved, try again.` |

`{0}` and `{1}` name instances.

| Key | English text |
|---|---|
| `crud.move.stays` | `{0} stays where it is.` |
| `crud.move.blocked` | `{0} stays where it is, so {1} can''t be moved past it.` |

## Actions and pages

`{0}` is the action or the page, `{1}` names the instance.

| Key | English text |
|---|---|
| `crud.action.title` | `{0}: {1}` |
| `crud.action.conflict` | `{1} was changed at the same time and the ''{0}'' action wasn''t performed, try again.` |
| `crud.action.notApplicable` | `The ''{0}'' action doesn''t apply to {1}.` |
| `crud.page.notApplicable` | `The ''{0}'' page doesn''t apply to {1}.` |

## The messages of a form, where `{0}` is the label of the field

| Key | English text |
|---|---|
| `crud.error.required` | `{0} is required.` |
| `crud.error.taken` | `{0} is already taken.` |

`{0}` is the list of labels before the last one, `{1}` the last one.

| Key | English text |
|---|---|
| `crud.error.takenTogether` | `{0} and {1} are already taken together.` |

`{1}` is a size.

| Key | English text |
|---|---|
| `crud.error.uploadTooLarge` | `{0} is larger than the {1} that can be uploaded.` |
| `crud.error.fileTooSmall` | `{0} has to be at least {1}.` |
| `crud.error.fileTooLarge` | `{0} can be {1} at most.` |

`{0}` is the label of the field.

| Key | English text |
|---|---|
| `crud.error.format` | `{0} has the wrong format.` |
| `crud.error.number` | `{0} has to be a number.` |
| `crud.error.date` | `{0} has to be a date.` |
| `crud.error.time` | `{0} has to be a time.` |
| `crud.error.dateTime` | `{0} has to be a date and time.` |

`{1}` is the label of the other field.

| Key | English text |
|---|---|
| `crud.error.sameAs` | `{0} has to be the same as {1}.` |
| `crud.error.notAccepted` | `{0} isn''t accepted.` |
| `crud.error.length` | `{0} has the wrong length.` |

`{1}` and `{2}` are counts of digits or characters.

| Key | English text |
|---|---|
| `crud.error.digitsAroundPoint` | `{0} can have at most {1,number,#} {1,choice,0#digits\|1#digit\|1<digits} before the decimal point and {2,number,#} {2,choice,0#digits\|1#digit\|1<digits} after it.` |
| `crud.error.digitsBetween` | `{0} has to have between {1,number,#} and {2,number,#} {2,choice,0#digits\|1#digit\|1<digits}.` |
| `crud.error.digitsAtMost` | `{0} can have at most {1,number,#} {1,choice,0#digits\|1#digit\|1<digits}.` |
| `crud.error.digitsAtLeast` | `{0} needs at least {1,number,#} {1,choice,0#digits\|1#digit\|1<digits}.` |
| `crud.error.lengthBetween` | `{0} has to be between {1,number,#} and {2,number,#} {2,choice,0#characters\|1#character\|1<characters} long.` |
| `crud.error.lengthAtMost` | `{0} can be at most {1,number,#} {1,choice,0#characters\|1#character\|1<characters} long.` |
| `crud.error.lengthAtLeast` | `{0} has to be at least {1,number,#} {1,choice,0#characters\|1#character\|1<characters} long.` |

`{1}` and `{2}` are the values.

| Key | English text |
|---|---|
| `crud.error.notEqual` | `{0} can''t be {1}.` |
| `crud.error.dateBetween` | `{0} has to be between {1} and {2}.` |
| `crud.error.dateAtLeast` | `{0} has to be on or after {1}.` |
| `crud.error.dateAtMost` | `{0} has to be on or before {1}.` |
| `crud.error.rangeBetween` | `{0} has to be between {1} and {2}.` |
| `crud.error.rangeAtLeast` | `{0} has to be at least {1}.` |
| `crud.error.rangeAtMost` | `{0} has to be at most {1}.` |

`{1}` is the list of the values.

| Key | English text |
|---|---|
| `crud.error.oneOf` | `{0} has to be one of {1}.` |
| `crud.error.email` | `{0} has to be an email address.` |
| `crud.error.url` | `{0} has to be a web address.` |
| `crud.error.regexp` | `{0} isn''t written the way it has to be.` |
| `crud.error.pickFromList` | `{0} has to be chosen from the list.` |
| `crud.error.choose` | `{0} has to be chosen.` |
| `crud.error.noSuchValue` | `There''s no {0} with that value.` |
| `crud.error.invalid` | `{0} isn''t valid.` |
