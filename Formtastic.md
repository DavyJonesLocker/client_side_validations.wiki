`ClientSideValidations` supports `Formtastic`.

Example:

```erb
<%= semantic_form_for @book, :validate => true do |book| -$>
```
## Turn off validation per input
If you want to turn off the validation for a particular input you have to use the :input_html syntax for Formtastic:

```haml
= semantic_form_for @user, :validate => true do |user|
  = user.input :email
  = user.input :username, :input_html => { :validate => false }
```

## Formtastic-Bootstrap

To support the [`Formtastic-Bootstrap`](https://github.com/mjbellantoni/formtastic-bootstrap) form builder for `Formtastic`, include the javascript found in [the gist at this link](https://gist.github.com/1510984) when displaying the form.
This would add the missing callbacks for showing and hiding form errors.