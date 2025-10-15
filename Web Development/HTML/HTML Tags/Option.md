- The `<option>` tag in HTML is used to define individual items within the dropdown list, which is typically created using the [[Select]] element.
- It allows users to choose from a list of options.
- Each option element represents a single choice within the dropdown list.
- The option tag can be used within the select `<optgroup>`, or `<datalist>` elements.
- The basic syntax of the `<option>` element is as follows:
```HTML
<option value="value">Display Text</option>
```
# Attributes
The option tag supports the following attributes:

| **Attribute** | **Description**                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------- |
| `value`       | Specifies the value sent to the server when the form is submitted. If omitted, the text content is used as the value. |
| `disabled`    | If present, this option can not be selected or activated.                                                             |
| `selected`    | Indicates that the option should be pre-selected when the page loads.                                                 |
| `label`       | Provides a shorter label for the option, which can be useful for the accessibility.                                   |
