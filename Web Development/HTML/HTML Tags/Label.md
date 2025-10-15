- The `<label>` tag is a crucial component for enhancing user accessibility and usability, particularly within [[Forms]].
- It serves as a definitions for various form controls, such as text fields, checkboxes and radio buttons.
- By adding the `<label>` to form control, screen readers can announce the label when the control is focused, aiding visually impaired users.
- Clicking on the label will focus or activate the associated input element, making it easier for users to interact with forms. This is particularly useful for small controls like checkboxes and radio buttons.
# Syntax
The `<label>` tag can be used in 2 different ways:
1. **Using the `for` attribute**
This method specifically associates the label with a specific form control by matching the `for` attribute of the `<label>` with the `id` of the input element.
> Using this method, the `for` attribute must match the `id` attribute of the input element.

**For example:** 
```HTML
<label for="name">Name:</label>
<input type="text" id="name" />
```
2. **Nesting input elements:**
An input element can be placed directly inside the `<label>` tag. This creates an implicit association without needing the `for` and `id` attributes.
**For example:**
```CSS
<label>Name:
	<input type="text" />
</label>
```
