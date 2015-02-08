To enable the validation of select2 inputs on form Submission add the following to your javascript after requiring `rails.validations` 

```javascript
ClientSideValidations.selectors.validate_inputs += ', .select2-container:visible +' +
' :enabled[data-validate]';
ClientSideValidations.selectors.inputs += ', .select2-container:visible + :enabled[data-validate]';
```

Requires this commit: [Fix for #454](https://github.com/bcardarella/client_side_validations/commit/1f07ef08ff478f054f52daa507a1e949b76ecaab)