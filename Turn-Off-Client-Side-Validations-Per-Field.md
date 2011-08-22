# Turn Off Client Side Validations Per Field
If you want to turn off validations for a particular form field it is very simple.

Let's assume you have a Person model with validations on the fields `:name`, `:email` and `:url`.

```erb
<%= form_for @person, :validate => true do |person| -%>
  <%= person.text_field :name -%>
  <%= person.text_field :email, :validate => false -%>
  <%= person.text_field :url -%>
<% end -%>
```

In the above example the `:name` and `:url` fields will perform client side validations but the `:email` field will not because the `:validate => false` option was passed.

## Filter Individual Validators
Only available in version 3.0.3+

You might want to ignore certain validators for a particular input on a form but not all of the validators. Assume the `:email` attribute has `presence`, `format` and `uniqueness` validators and you only want the `format` validator to work:

```erb
<%= form_for @person, :validate => true do |person| -%>
  <%= person.text_field :name -%>
  <%= person.text_field :email, :validate => { :presence => false, :uniqueness => false } -%>
  <%= person.text_field :url -%>
<% end -%>
```

Note that the above example applies to Rails' standard `:form_for` form helpers. Users of [[SimpleForm]] and [[Formtastic]] should use the `:input_html` option instead of `:validate`.