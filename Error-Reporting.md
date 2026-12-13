RIFE2's [validation API](Validation) allow you to generate lists of validation
errors that can be used to provide feedback to your users any way you see fit.

RIFE2 also provides the `ValidationBuilderHtml` helper class that greatly
facilitates displaying and formatting validation errors when using RIFE2's
template engine. The main method available for error reporting is:
`generateValidationErrors(template, errors)`.

This is how you could use it in our example, instead of the manual error
handling:

```java
    if (!person.validate()) {
        // person is invalid
        var builder = new ValidationBuilderHtml();
        builder.generateValidationErrors(t, person.getValidationErrors());
    } else {
        // person is valid
    }
```

> **TIP** : You can find a [complete example](https://github.com/rife2/rife2/blob/main/examples/main/java/rife/examples/HelloValidation.java)
of how to use error reporting in the RIFE2 GitHub repository.

The validation builder relies on a series of template value and block tags
to automatically display validation errors in a fully customizable way.

## Validation builder tags

When using `ValidationBuilderHtml`, the following template tags are supported:

```html
<!--v errors:*/-->                            // catch-all error area
<!--b errors:*--><!--/b-->                    // decoration of the catch-all error area
<!--v errors/-->                              // location of errors in an error area 
<!--b errormessage:*--><!--/b-->              // catch-all decoration of error messages
<!--v errormessage/-->                        // error message location in the decoration
<!--v errors:[subject1,...]/-->               // specific error area for one or more [subjects]
<!--b errors:[subject1,...]--><!--/b-->       // error area decoration for one or more [subjects]
<!--b errormessage:[subject1,...]--><!--/b--> // error message decoration for one or more [subjects]

<!--b [identifier]:[subject]--><!--/b-->      // error message for specific [identifier] and [subject]
<!--b error:[subject]--><!--/b-->             // catch-all error message for a specific [subject]
<!--b [identifier]:*--><!--/b-->              // catch-all error message for a specific [identifier]
<!--b error:*--><!--/b-->                     // catch-all error message when others don't match
```

The identifiers mentioned above are the `ValidationError` identifiers. The
following are supported by the standard RIFE2 validation errors, but any
other validation error identifier that you generate with custom validation rules
are also supported:

```plain
mandatory
uniqueness
wrongLength
wrongFormat
notNumeric
unexpected
incomplete
invalid
different
```

The subjects are the ones you created validation rules or constraints for.

## Validation builder example

Let's take a look at an example:

```html
  <!--v errors:*--><!--/v-->
  <!--b errors:*-->
    <div class="error-area">
      <p>Please resolve the following errors:</p>
      <ul>
        <!--v errors/-->
        <!--b errormessage:*-->
          <li><!--v errormessage/--></li>
        <!--/b-->
      </ul>
    </div>
  <!--/b-->
```

The example above defines the following:
* `<!--v errors:*-->`  
  Only one catch-all error area value tag, all the errors will be displayed there.
* `<!--b errors:*-->`  
  Only one error area decoration block, the catch-all one, creating a div
  with a paragraph and an unordered list.
* `<!--v errors/-->`  
  The errors will be generated inside the unordered list.
* `<!--b errormessage:*-->`  
  Only one error message decoration block is set up, creating list items.
* `<!--v errormessage/-->`  
  The error message will be displayed between the list item tags.

The error messages could for example be as follows:

```html
  <!--b mandatory:name-->The name is required.<!--/b-->
  <!--b mandatory:email-->The email is required.<!--/b-->
  <!--b invalid:email-->The email has the wrong format.<!--/b-->
```

You can find the [complete template code](https://github.com/rife2/rife2/blob/main/examples/main/resources/templates/HelloValidation.html)
of this example in the RIFE2 GitHub repository.

A block that leaves out `<!--v errors/-->` shows the same text for any errors,
once, which suits a login form that shouldn't say which field was wrong:

```html
  <!--v errors:*--><!--/v-->
  <!--b errors:*-->The login or the password isn't right.<!--/b-->
```

> **NOTE:** An `errors` block without `<!--v errors/-->` is supported as of
> RIFE2 v1.11.

> **NOTE:** All the other template engine features continue to be supported,
> including [filtered tags](Filtered-Template-Tags), which means that the
> template messages can for instance use the existing localization features.

Imagine now that for the email errors, we don't want them to be reported in the
catch-all area, but to have them inlined above the email form field
instead. This could for example look like this:

```html
    <!--v errors:email--><!--/v-->
    <!--b errors:email-->
    <div class="error-inlined"><!--v errors/--></div>
    <!--/b-->
    <!--b errormessage:email--><!--v errormessage/--><br><!--/b-->
    Email <input name="email"/><br>
```

The previously defined catch-all tags still continue to function for any
validation errors that don't concern the email subject, but when the email 
subject has an error, these tags are now defined:

* `<!--v errors:email-->`  
  The area where the email errors will appear, if there are any.
* `<!--b errors:email-->`  
  The error area decoration block for email errors only creates a div with a
  dedicated CSS class.
* `<!--b errormessage:email-->`  
  The error message decoration for email errors only adds a linebreak after the
  error message.

## Error marking

A very common error reporting approach is to mark form fields that are
invalid with a different color or style. The `ValidationBuilderHtml` class has
a separate method for this: `generateErrorMarkings(template, errors)` and you
can use it together with the `generateValidationErrors(template, errors)`
method, or on its own.

For example:

```java
    if (!person.validate()) {
        // person is invalid
        var builder = new ValidationBuilderHtml();
        builder.generateValidationErrors(t, person.getValidationErrors());
        builder.generateErrorMarkings(t, person.getValidationErrors());
    } else {
        // person is valid
    }
```

These are the template tags that are specific for the error marking:

```html
<!--b mark:error--><!--/b-->        // default marking content to use
<!--v mark:[subject1,...]/-->       // position where marking one or more [subjects]
<!--b mark:error:[alt1]--><!--/b--> // different [alt1] marking content to use
<!--v mark:[alt]:[subject1,...]/--> // positing where [alt1] marking one or more [subjects]
```

We can for example update our example template to change the CSS class of
the form field label and input when it's erroneous:

```html
  <!--b mark:error-->error-mark<!--/b-->
  <form method="post">
    <label class="{{v mark:name}}{{/v}}" for="name">Name</label>
    <input class="{{v mark:name/}}" id="name" name="name"/><br>

    <label class="{{v mark:email}}{{/v}}" for="email">Email</label>
    <input class="{{v mark:email/}}" id="email" name="email"/><br>

    <input type="submit"/>
  </form>
```

---

*Next learn more about [Form Generation](Form-Generation)*