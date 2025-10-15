- The `<form>` element allows the collection of user input through various interactive controls.
- It acts as a container for different types of input elements, allowing user to submit the data to a server for processing.
- The basic structure of the form element is as follows:
```HTML
<form action="URL" method="GET | POST">
	<!-- Input elements -->
</form>
```
# Attributes
- `action`: Specifies the URL where the form data will be sent upon submission.
- `method`: It determines how the data will be sent. Common methods include:
	- `GET`: Appends data to the URL, visible in the address bar.
	- `POST`: Sends data in the body of the request, not visible in the URL.
# Input Elements
Forms can contain input elements that can take different types of input based on the `type` attribute specified. These types are as follows:
- `text`: A single-line text field.
- `password`: A field that hides user input.
- `submit`: A button to submit the form.
- `radio`: Allows selection of one option from a group.
- `checkbox`: Enables multiple selections from a set of options.

**Attributes for input elements:**

| **Attribute**  | **Description**                                                                                  | **Applicable Input Types**                                 |
| -------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| `type`         | Specifies the type of input control(text, password, checkbox, etc.)                              | All input types                                            |
| `name`         | Defines the name of the input element, which is sent to the server when the form is submitted.   | All input types                                            |
| `value`        | Sets the initial value of the input field.                                                       | All except `image`                                         |
| `id`           | Assigns a unique identifier to the input element.                                                | All input types                                            |
| `placeholder`  | Provides a short hint describing the expected value of the input field.                          | text, search, url, number, tel, email, password            |
| `required`     | Indicates that the input field must be filled before submitting the form.                        | All except hidden, range, color, and buttons.              |
| `readonly`     | Makes the input field non-editable while still allowing its value to be submitted.               | All input types                                            |
| `disabled`     | Disables the input field, preventing user interaction and submission of its value.               | All input types                                            |
| `size`         | Specifies the visible width of an input field in characters.                                     | text, search, tel, url, email, password                    |
| `maxlength`    | Limits the maximum number of characters that can be entered in a text field.                     | text, email, password                                      |
| `minlength`    | Sets a minimum number of characters required in a text field.                                    | text, email, password                                      |
| `min`          | Defines a minimum value for numeric or dates input.                                              | number, date, datetyme-local                               |
| `max`          | Defines a maximum value for numeric or date inputs.                                              | number, date, datetyme-local                               |
| `multiple`     | Allows multiple values to be entered in fields like file uploads or emails.                      | email, file                                                |
| `pattern`      | Specifies a regular expression that the input's value must match for validation upon submission. | text, search, url, tel, email, password                    |
| `autofocus`    | Automatically focuses on the element when the page loads.                                        | All input types                                            |
| `autocomplete` | Indicates whether browser should enable autocomplete for this field.                             | text-based inputs(not applicable to checkboxes or buttons) |
# Text area
We can also include a text area within a form. It is used for multi-line text input, such as comments or feedbacks.
**For example:**
```HTML
<textarea rows="4" cols="50" name="message"></textarea>
```
> We can also include select elements for a drop-down list and buttons in the form.
# Grouping Elements
We can group elements within the form using `<fieldset>` element.
- It groups related element within the form and visually separates them with a border.
- It uses `<legend>` element which provides a caption for the `<fieldset>` describing its contents.
- It follows the following syntax:
```HTML
<fieldset>
	<legend>Personal Information</legend>
	<label for="fname">First Name:</label>
	<input type="text" id="fname" name="fname" />
</fieldset>
```
# Data Lists
- `<datalist>` specifies predefined options for an `<input>` element, allowing users to select from suggestions as they type
**For example:**
```HTML
<input list="browsers"> 
<datalist id="browsers"> 
	<option value="Chrome"> 
	<option value="Firefox"> 
</datalist>
```
## Key Features
**Autocomplete Functionality:**
- The `<datalist>` elements offer a dropdown list of suggestions that appear as the user types in an associated `<input>` field.
- It helps users quickly find and select options without needing to type the entire thing.

**Association with `<input>`:**
- To link a `<datalist>` with an `<inpur>` field, the input must have a list attribute that matches with the id of the `<datalist>`.
- This binding is crucial for the functionality to work correctly.
## Differences From [[Select]]
- `<select>` restricts users to choose the options provided only from the predefined list.
- `<datalist>` allows users to either select from the provided suggestions or enter their own input.
# Output
- It displays results from calculations or operations performed via JavaScript.
**For example:**
```HTML
<output name="result"></output>
```