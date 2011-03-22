# Client Side Validation Callbacks

`ClientSideValidations` will run callbacks based upon the state of the element or form. The following callbacks are supported:

* `clientSideValidations.elementValidateAfter(element, eventData)`
* `clientSideValidations.elementValidateBefore(element, eventData)`
* `clientSideValidations.elementValidateFail(element, message, eventData)`
* `clientSideValidations.elementValidatePass(element, callback, eventData)`
* `clientSideValidations.formValidateAfter(element, eventData)`
* `clientSideValidations.formValidateBefore(element, eventData)`
* `clientSideValidations.formValidateFail(element, eventData)`
* `clientSideValidations.formValidatePass(element, eventData)`

The names of the callbacks should be pretty straight forward. For example, `clientSideValidations.formValidateFail` will be called if a form failed to validate. And `clientSideValidations.elementValidateBefore` will be called before that particular elements validations are run.

All element callbacks will receive the element in a jQuery object as the first paramater and the eventData object as the second paramater. `clientSideValidations.elementValidateFail()` will receive the message of the failed validation as the second paramater and the eventData object as the third. `clientSideValidations.elementValidatePass()` will receive the callback for removing the error fields. This callback must be called in the callback in some fashion. (either after a blocking event or as a callback for another event, such as an animation)

All form callbacks will receive the form in a jQuery object as the first paramater and the eventData object as the second paramater.

Here is an example callback for sliding out the error message when the validation fails then sliding it back in when the validation passes:
```javascript
// You will need to require 'jquery-ui' for this to work
// public/javascripts/client-side-validations-callbacks.js
clientSideValidations.elementValidateFail = function(element, message) {
  element.parent().find('.message').hide().show('slide', {direction: "left", easing: "easeOutBounce"}, 1000);
}

clientSideValidations.elementValidatePass = function(element, callback) {
  // Take note how we're passing the callback to the hide() 
  // method so it is run after the animation is complete.
  element.parent().find('.message').hide('slide', {direction: "left"}, 500, callback);
}
```
```css
/* public/stylesheets/application.css */
.message {
  background-color: red;
  border-bottom-right-radius: 5px 5px;
  border-top-right-radius: 5px 5px;
  padding: 2px 5px;
}

div.field_with_errors div.ui-effects-wrapper {
  display: inline-block !important;
}
```

Finally uncomment the ActionView::Base.field_error_proc override in `config/initializers/client_side_validations.rb`