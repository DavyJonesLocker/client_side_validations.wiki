`ClientSideValidations` supports `Formtastic`. There is a load order issue, `ClientSideValidations` needs to be required before `Formtastc`.

Example:
```erb
<%= semantic_form_for @book, :validate => true do |book| -$>
```