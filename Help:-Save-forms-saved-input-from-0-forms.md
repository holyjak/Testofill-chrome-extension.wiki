You invoked "Save form(s)" on a form and expected it to be saved in Testofill's options but instead got notified that

> Input from 0 forms has been saved [...]
> (See console log for details)

This happens because only forms with "relevant," user-editable fields are saved, i.e. fields that:

- have a `name` or `id`
- have a value
- are not `disabled` or `readonly`
- are not `<input type=hidden>`

If you think that the input from your form should have been saved, consider [opening an issue](../issues)
