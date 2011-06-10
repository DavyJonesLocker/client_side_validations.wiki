The validators `Devise` puts on your models are set with conditionals. `ClientSideValidations` will filter out all validators with conditionals by default, so you will need to override the conditional in your form.

For the default Rails form helpers:

```erb
<%= form_for @user, :validate => true do |u| %>
  <%= u.text_field :email, :validate => true %>
<% end %>
```

For SimpleForm:

```erb
<%= simple_form_for @user, :validate => true do |u| %>
  <%= u.input :email, :input_html => {:validate => true} %>
<% end %>
```

