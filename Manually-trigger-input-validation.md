Use the following "script":

```js
$input = $('#validated_input')
$form = $input.closest('form')

$input.data('changed', true)
$input.isValid($form[0].ClientSideValidations.settings.validators)
```

It might not work for multiple inputs selected at once by `$input`.


_Gem version 3.2.7_