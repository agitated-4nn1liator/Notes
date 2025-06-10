- The `<select>` tag is used to create a drop-down list, allowing users to select one or more options from the predefined list.
- It is used to display a list of options defined using he [[Option]] tags, which can be selected by the users.
# Syntax
The basic syntax of the `<select>` tag is as follows:
```HTML
<select>
	<option value="option1">Option 1</option>
	<option value="option2">Option 2</option>
</select>
```
# Attributes
The `<select>` tag supports the use of following attributes:

| **Attribute** | **Description**                                                   |
| ------------- | ----------------------------------------------------------------- |
| `name`        | Defines the name of the dropdown, used when submitting form data. |
| `id`          | Provides a unique identifier for the dropdown.                    |
| `multiple`    | Allows multiple selections, if included.                          |
| `size`        | Specifies how many options are visible without scrolling.         |
| `disabled`    | Disables the dropdown, preventing user interaction.               |
| `required`    | Indicates that an option must be selected before form submission. |
| `autofocus`   | Automatically focuses on the dropdown when the page loads.        |
# Using Multiple Selections
To enable multiple selections, we just need to include the `multiple` attribute in the `<select>` tag.
**For example:**
```CSS
<select name="languages" id="languages" multiple>
	<option value="javascript">JavaScript</option>
	<option value="python">Python</option> 
	<option value="java">Java</option> 
</select>
```
> In this case, users can select multiple options by holding down the `ctrl` or Command key.
# Grouping Options
- We can use `<optgroup>` tag inside the `<select>` tag to group related options together.
- This improves the clarity of the provided options and give them a nice structure.

**For example:**
```HTML
<select name="fruits"> 
	<optgroup label="Citrus"> 
		<option value="orange">Orange</option> 
		<option value="lemon">Lemon</option> 
	</optgroup> <optgroup label="Berries"> 
		<option value="strawberry">Strawberry</option> 
		<option value="blueberry">Blueberry</option> 
	</optgroup> 
</select>
```
**Attributes in `<optgroup>`:**
The `<optgroup>` tag is used to group related option elements. 
It supports the following attributes:

| **Attribute** | **Description**                                                                                                                   |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `label`       | This mandatory attribute specifies the label for the group of options. It provides a heading that appears in the list of options. |
| `disabled`    | It disables the entire group of options within that `<optgroup>`.                                                                 |
