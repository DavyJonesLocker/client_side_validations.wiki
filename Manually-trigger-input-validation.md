You can manually trigger validations in this way:

```js
$input     = $('#validated_input');
$form      = $input.closest('form');
validators = $form[0].ClientSideValidations.settings.validators;

// Validate a single field
$input.isValid(validators);

// Validate the whole form
$form.isValid(validators);
```

It might not work for multiple inputs selected at once by `$input`.

You may also trigger a `focusout` event: `$('#validated_input').trigger('focusout');`
