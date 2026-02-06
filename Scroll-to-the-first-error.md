This is an example implementation, you may require more checks:

```js
ClientSideValidations.callbacks.form.fail = ($form, eventData) ->
  settings = $form[0].ClientSideValidations.settings
  $('html').animate
    scrollTop: $form.find(".#{settings.html_settings.wrapper_error_class}").offset().top
```
