The pages of a [CRUD administration](CRUD-Administration) come with their own
stylesheet, which you can change from your own stylesheet without replacing
anything.

> **NOTE:** the CRUD administration is available as of RIFE2 v1.11.

## The stylesheet of the administration

The administration serves its stylesheet from its own route under the group
that it's mounted in, so nothing has to be served alongside it. The path of
that route includes a fingerprint of the styles, so a browser is told to keep
the stylesheet for a year, and only fetches it again when it changes.

All of these styles are in a cascade layer named `crud`, so your own styles
take precedence over them without having to be more specific.

## Custom properties

The styles use custom properties for their colors, fonts and sizes, which you
change on `.crud-admin`:

```css
.crud-admin {
    --crud-accent: #7a3ea1;
    --crud-radius: 2px;
}
```

These are the colors: `--crud-bg`, `--crud-surface`, `--crud-ink`,
`--crud-muted`, `--crud-border`, `--crud-control-border`, `--crud-accent`,
`--crud-accent-ink`, `--crud-accent-text`, `--crud-danger`,
`--crud-danger-ink`, `--crud-danger-text`, `--crud-focus`, `--crud-good-bg`,
`--crud-warn-bg`, `--crud-error-bg` and `--crud-target-bg`.

The accent and the danger color fill buttons and the current page, and their
`-text` versions color text and links, so a light brand color can fill while
a darker one keeps the text readable:

```css
.crud-admin {
    --crud-accent: #f59e0b;
    --crud-accent-ink: #1f1300;
    --crud-accent-text: #9a5b00;
}
```

The `-text` versions follow the accent and the danger color unless you set
them, and so does the focus ring, which follows `--crud-accent-text`.

These set the layout and the type: `--crud-font`, `--crud-font-size`,
`--crud-width`, `--crud-menu-width`, `--crud-radius`, `--crud-gap`,
`--crud-cell-pad` and `--crud-details-height`, the height after which a tall
value in the details of an instance, like a renderer's markup, scrolls inside
its box.

## Light and dark

The pages follow the light or dark appearance of the system. Each color holds
both of its values with `light-dark()`, apart from `--crud-focus` and the
`-text` versions, which follow the colors above. A single value, like the accent above, is used in both
appearances, and you give both values to keep them apart:

```css
.crud-admin {
    --crud-accent: light-dark(#7a3ea1, #c79be6);
}
```

Setting `color-scheme: light` or `color-scheme: dark` on `:root` and
`.crud-admin` keeps the pages in one appearance, scrollbars included:

```css
:root, .crud-admin { color-scheme: light; }
```

## Adding your own stylesheet

`head` adds what you give it to the head of every page:

```java
group("/admin", new CrudAdmin(datasource)
    .head("<link rel=\"stylesheet\" href=\"/css/admin.css\">")
    .entity(Article.class));
```

What you add is written into the page as it is, without being encoded.

When the stylesheet comes from your own route, give its path an ending
other than `.css`, since a request that ends in `.css` goes to the static files
of the container instead of to the routes. `head` also takes a function of the
request, which can build the URL of that route and keeps working under any
context path:

```java
.head(c -> "<link rel=\"stylesheet\" href=\"" + c.urlFor(adminStyles) + "\">")
```

`headTemplate` adds a template instead, which is processed like printing it
would, so a `route:` tag builds that URL without any code. The tag starts from
the administration, so the route of your site is named with a dot in front of
it:

```java
.headTemplate(c -> c.template("admin.head"))
```

```html
<link rel="stylesheet" href="{{v route:.adminStyles/}}">
```

## Styling one entity or one kind of page

Every page of an entity has the class `crud-entity-` followed by its slug, so
that you can style one entity without the others:

```css
@media (min-width: 34.01rem) {
    .crud-entity-article .crud-col-title { width: 40%; }
}
```

The media query keeps that width away from narrow screens, where each row of a
list is a card and a cell takes the width it has. The pages that don't belong
to one entity, like the dashboard, don't have an entity class.

Every page also has `crud-page-` followed by `dashboard`, `browse`, `add`,
`edit`, `delete`, `action` or `custom`, since the add form and the edit form
are otherwise the same:

```css
.crud-page-edit .crud-form { border-left: 3px solid var(--crud-accent); }
```

That's also how the list gets more room than the forms, which would otherwise
stretch as wide:

```css
.crud-page-browse { --crud-width: 80rem; }
```

A move only answers a POST and redirects, so `crud-page-move` only shows on the
page that refuses a move to somebody without the role of the entity. The
content of your own page is in a `crud-custom` element that also has
`crud-custom-` followed by the name of the page.

## Classes of the parts of a page

The controls of a form have `crud-input`, `crud-textarea`, `crud-select` or
`crud-checkbox`, and each one has the id `crud-` followed by the name of its
property:

```css
.crud-select { text-transform: uppercase; }
#crud-title { font-size: 1.4rem; }
```

The other parts that you're most likely to change are marked the same way:

- The header and the cells of a column, and its line in the details above the
  edit form or before a deletion or an action, have `crud-col-` followed by the name of the
  property, and `crud-type-text`, `crud-type-number`, `crud-type-bool`,
  `crud-type-date`, `crud-type-reference` or `crud-type-file` for the kind of
  value. Numbers are
  aligned at the end of their column.
- A reference to an instance of another entity shows its name, as a link in
  `crud-reference` when it leads to that instance's edit page. The link has
  the accent color.
- Each list of the instances that point at the one that's edited or deleted
  is a `crud-related` section with a heading and a list, followed by a
  `crud-related-more` line when it names only the first 20 or
  when there's nothing in it yet. The links to all of
  them and to the add form have the `crud-related-link` class.
- A boolean shows as Yes or No, in `crud-bool` with `crud-bool-yes` or
  `crud-bool-no`.
- Every row has the id `crud-row-` followed by its identifier. After an edit, a
  move or an action, the list comes back on the page it was on, with the row
  that changed highlighted in `--crud-target-bg` when it's still on that page.
  After an addition, the list opens on the page that shows the new row,
  highlighted the same way.
- A field of a form is `crud-field` and `crud-field-` followed by the name of
  the property, and a checkbox field also has `crud-checkfield`, which puts the
  checkbox before its label.
- A relationship to several instances is a `crud-picks` field set, with a
  `crud-pick` label around the checkbox of each instance, or a
  `crud-picks-none` line when there's nothing to pick from yet. Its id is
  `crud-` followed by the name of the property, like a control's.
- A file field is a `crud-file` input. On an edit page, a `crud-filecurrent`
  block above it says what's stored, or holds the `crud-cell-html` of a
  `showFile` view, with a `crud-download` link, and a `crud-fileremove` label
  underneath it holds the checkbox that removes the stored file. A
  `crud-fileagain` line under the file field of a refused form says to choose
  the file again, when a file was chosen and the field has no error of its own. A listed file shows a `crud-download` link in its column, with
  the accent color.
- The page links underneath a list are `crud-page`, with `crud-page-current`
  for the page that's shown and `crud-page-disabled` for a link that leads
  nowhere from it.
- The header of every page is `crud-header`, and the title in it, which leads
  to the overview, is `crud-brand`.
- The entry of the menu for the page you're on has `crud-current`.
- The cards on the overview are the items of the `crud-cards` list.
- A card on the overview has `crud-card-label` for the name of the entity,
  `crud-card-count` for its count, and `crud-card-summary` for the line that
  you set with `summary`.
- The cell whose text names its row also has `crud-rowname`, which a card on a
  phone shows in bold.
- A column marked with `secondaryColumns` has `crud-secondary` on its header and cells,
  which hides it between 34rem and 64rem. A list made wider with `--crud-width`
  can hide it up to that width instead:

  ```css
  @media (min-width: 34.01rem) and (max-width: 80rem) {
      .crud-table .crud-secondary { display: none; }
  }
  ```
- The filters above a list are in `crud-filters`, a grid with the labels in
  one column. Each one is a `crud-filter` with its `crud-filter-label`, then
  its `crud-filter-options` with a `crud-filter-option` for every value, and
  `crud-filter-current` on the one that applies. A filter on a reference is a
  form with a `crud-filter-select` and a button instead.
- A cell that a renderer fills with markup holds it in `crud-cell-html`.
- Help underneath a field is `crud-help`.
- The values above the edit form are a `crud-details` list that also has
  `crud-unentered`. The buttons of the row pages and row links of the instance
  are above them, in `crud-formpages`.
- The button that confirms a deletion or an action has `crud-confirm`, in a
  `crud-form` like the add and edit forms.
- A long text in the details is a `crud-long` value: its first lines are in
  `crud-long-start`, and the popover that shows all of it is `crud-long-full`,
  with the text in `crud-long-text`, which scrolls between the heading and the
  Close button.
- The menu is `crud-menu`, a list of links with a `crud-menu-group` for each
  group, which holds its heading in `crud-menu-group-label` and its own list.
  It's a column of `crud-layout` next to `crud-main`, and on a screen narrower
  than `48rem` the `crud-menu-toggle` button in the header opens it as a
  popover.
- The links of `link` are in `crud-links` in the header. One to a route that
  only takes a POST, like a logout, is a `button` in a form inside it. On a
  screen narrower than `48rem` they're on a row of their own under the title,
  which scrolls sideways when they don't fit.
- The message at the top of a page is `crud-flash`, with `crud-flash-good` when
  something happened, `crud-flash-warn` when it didn't, and `crud-flash-error`
  when the database refused it.

On a screen narrower than `34rem`, each row of a list is a card that labels its
values with the names of their columns.
