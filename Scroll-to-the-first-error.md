This is an example implementation, you may require more checks:

```js
ClientSideValidations.callbacks.form.fail = function($form, eventData) {
  const settings = $form[0].ClientSideValidations.settings;
  const $errorElement = $form.find(`.${settings.html_settings.wrapper_error_class}`);

  if ($errorElement.length) {
    $('html').animate({
      scrollTop: $errorElement.offset().top
    });
  }
};
```
