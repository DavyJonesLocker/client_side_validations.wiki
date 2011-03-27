# Callbacks

`ClientSideValidations` will run callbacks based upon the state of the element or form. The following callbacks are supported:

* `clientSideValidations.callbacks.element.after(element, eventData)`
* `clientSideValidations.callbacks.element.before(element, eventData)`
* `clientSideValidations.callbacks.element.fail(element, message, callback, eventData)`
* `clientSideValidations.callbacks.element.pass(element, callback, eventData)`
* `clientSideValidations.callbacks.form.after(element, eventData)`
* `clientSideValidations.callbacks.form.before(element, eventData)`
* `clientSideValidations.callbacks.form.fail(element, eventData)`
* `clientSideValidations.callbacks.form.pass(element, eventData)`

The names of the callbacks should be pretty straight forward. For example, `clientSideValidations.callbacks.form.fail` will be called if a form failed to validate. And `clientSideValidations.callbacks.element.before` will be called before that particular element's validations are run.

All element callbacks will receive the element in a jQuery object as the first paramater and the eventData object as the second paramater. `clientSideValidations.callbacks.element.fail()` will receive the message of the failed validation as the second paramater, the callback for adding the error fields as the third and the eventData object as the third. `clientSideValidations.elementValidatePass()` will receive the callback for removing the error fields. The error field callbacks must be run in your custom callback in some fashion. (either after a blocking event or as a callback for another event, such as an animation)

All form callbacks will receive the form in a jQuery object as the first paramater and the eventData object as the second paramater.

Here is an example callback for sliding out the error message when the validation fails then sliding it back in when the validation passes:
```javascript
// You will need to require 'jquery-ui' for this to work
// public/javascripts/rails.validations.callbacks.js
clientSideValidations.callbacks.element.fail = function(element, message, callback) {
  callback();
  if (element.data('valid') !=== false) {
    element.parent().find('.message').hide().show('slide', {direction: "left", easing: "easeOutBounce"}, 500);
  }
}

clientSideValidations.callbacks.element.pass = function(element, callback) {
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