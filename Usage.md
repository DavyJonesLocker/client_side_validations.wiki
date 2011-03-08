To start using `client_side_validations` you need to be using [jQuery](http://jquery.com)

1. Add `client-side-validations.js` to your layout
```erb
<%= javascript_include_tag 'jquery', 'rails' 'client-side-validations' -%>
```

2. Tell the a given form that you want to turn on validations
```erb
<%= form_for @person, :validate => true do |person| -%>
```