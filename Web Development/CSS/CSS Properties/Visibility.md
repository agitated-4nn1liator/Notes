- The `visibility` property is used to control the visibility of the elements on the web page without altering the layout.
- It allows developers to hide the elements while still maintaining their space in the document flow.
- The syntax for the `visibility` property is as follows:
```CSS
visibility: visible | hidden | collapse | initial | inherit;
```
# Values
The `visibility` property can take several values, such as:
- `visible`: This is the default value, where the element is displayed normally.
- `hidden`: The element is not visible, but still occupies the space in the layout.
- `collapse`: It is primarily used for table rows and columns. It hides the element and removes it from the layout flow (similar to `display: none`), but only applies to specific table-related elements.
- `initial`: Resets the property to its default value.
- `inherit`: The element inherits this property from its parent.
# Characteristics
1. **Space allocation**
	- When an element is set to hidden, it still remains in the document flow.
	- This ensures that other elements do not occupy that space.
	- This differs from `display: none`, which removes the element from the layout flow.
2. **Use Cases**
	- It is often used when you want to hide the element temporarily without affecting the entire layout.
	- **For example,** you might want to hide a menu item until the user hovers over a related element.

