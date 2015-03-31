To enable the validation of select2 inputs on form Submission add the following to your javascript after requiring `rails.validations` 

```javascript
ClientSideValidations.selectors.validate_inputs += ', .select2-container:visible + :enabled[data-validate]';
ClientSideValidations.selectors.inputs += ', .select2-container:visible + :enabled[data-validate]';
```

This is just validation after form submission. Real client side validation is still not documented.