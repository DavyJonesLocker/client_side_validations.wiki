To start using `client_side_validations` you need to be using [jQuery](http://jquery.com)

1. Add `rails.validations.js` to your layout
```erb
<%= javascript_include_tag 'jquery', 'rails' 'rails.validations' -%>
```

2. Tell a form that you want to turn on validations
```erb
<%= form_for @person, :validate => true do |person| -%>
```

`ClientSideValidations` only works within the context of a form builder. So using the [form_tag](http://api.rubyonrails.org/classes/ActionView/Helpers/FormTagHelper.html#method-i-form_tag) method will not work.

Also, while `ClientSideValidations` supports nested fields it will only work with the form builder's [fields_for](http://api.rubyonrails.org/classes/ActionView/Helpers/FormBuilder.html#method-i-fields_for) method, not the stand alone.