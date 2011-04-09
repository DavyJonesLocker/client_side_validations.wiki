# Paperclip

If you want to validate the presence of the file on your form you'll need to add a presence validator for the attribute being used by Paperclip

```ruby
has_attachement :file
validates_presence_of :file
```