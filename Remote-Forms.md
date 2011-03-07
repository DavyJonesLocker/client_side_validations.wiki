# Remote Forms

If you are using `:remote => true` on a Rails form and Client Side Validations are not working on form submission it is most likely because the `rails.js` file is being loaded before `client-side-validations.js`. Make sure `client-side-validations.js` is loaded right after jQuery and before rails.js

The reason for this issue is because `rails.js` will attach an onSubmit event to any `data-remote` forms. This happens in the order the event is attached. The actual `data-remote` forms are never submitted. In the background an anonymous form is generated and submitted. So the Client Side Validation form submit event is never triggered.