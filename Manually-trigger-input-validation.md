# Option 1

```js
$('#validated_input').change().focusout();
```

# Option 2

```js
$input = $('#validated_input');
$form = $input.closest('form');

$input.data('changed', true);
$input.isValid($form[0].ClientSideValidations.settings.validators);
```

It might not work for multiple inputs selected at once by `$input`.

It also works with the whole form by calling `$form.isValid($form[0].ClientSideValidations.settings.validators);` instead.


_Gem version 9.3.1_