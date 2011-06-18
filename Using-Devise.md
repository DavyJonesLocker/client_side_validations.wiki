The validators `Devise` puts on your models are set with conditionals. `ClientSideValidations` will filter out all validators with conditionals by default, so you will need to override the conditional in your form.

For the default Rails form helpers:

```erb
<%= form_for @user, :validate => true do |u| %>
  <%= u.text_field :email, :validate => true %>
<% end %>
```

Please note the different sytnax if you are using [[SimpleForm]] or [[Formtastic]].

For using client_side_validations with devise forms displayed by alternate controllers, such as on your home page, [see here](https://github.com/plataformatec/devise/wiki/How-To:-Display-a-custom-sign_in-form-anywhere-in-your-app).