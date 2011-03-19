# Client Side Validation Callbacks

`ClientSideValidations` will run callbacks based upon the state of the element or form. The following callbacks are supported:

* `clientSideValidations.elementValidateAfter()`
* `clientSideValidations.elementValidateBefore()`
* `clientSideValidations.elementValidateFail()`
* `clientSideValidations.elementValidatePass()`
* `clientSideValidations.formValidateAfter()`
* `clientSideValidations.formValidateBefore()`
* `clientSideValidations.formValidateFail()`
* `clientSideValidations.formValidatePass()`

The names of the callbacks should be pretty straight forward. For example, `clientSideValidations.formValidateFail` will be called if a form failed to validate. And `clientSideValidations.elementValidateBefore` will be called before that particular elements validations are run.

All element callbacks will receive the element in a jQuery object as the first paramater and the eventData object as the second paramater. `clientSideValidations.elementValidateFail()` is different, it will receive the message of the failed validation as the second paramater and the eventData object as the third.

All form callbacks will receive the form in a jQuery object as the first paramater and the eventData object as the second paramater.