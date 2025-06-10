#accessibility
# Role
- It is a crucial component for enhancing accessibility and providing semantic meaning of the web content.
- It is primarily used to inform assistive technologies, such as screen readers, about the purpose of an element in the web page.
- It is particularly important for elements that do not have any semantic meaning by default, such as `div` or `span`, allowing developers to explicitly specify their roles in the web page.

**Purpose of the Role attribute:**
1. **Accessibility enhancement:** It helps assistive technologies infer the purpose of the elements within the page. **For example,** using a `role="button"` on an anchor tag will inform the screen readers that the tag is intended as a button and should be treated as one.
2. **Semantic clarity:** By explicitly specifying the roles of the element, we can give elements a more semantic meaning. This helps structure the document better, especially in big web where elements may not have clear semantics.
3. **Support for [[WAI-ARIA]]:** The role attribute is integral to WAI-ARIA(Web Accessibility Initiative - Accessible Rich Internet Application) specification, which aims to improve the accessibility of web applications. It allows developers to use pre-defined roles that enhance the semantic understanding of web content by assistive technologies.

**Categories of Roles:**
Roles can be categorized in 4 main types:
- **Abstract roles:** These are general categories that describe a broader functionality, such as widget.
- **Widget Roles:** Specify roles for interactive elements, such as buttons or check boxes.
- **Document Structure Roles:** They define the structural elements of the document, such as articles or sections.
- **Landmark roles:** These help identify the regions of the page, such as banner or navigation.

**Usage example:**
```HTML
<a href="#" role="button">Button</a>
```

**Best Practices:**
- While using the role attribute can enhance accessibility, it is recommended to use native HTML elements whenever possible, as they come with built-in semantics.
- **For example,** using a button element is preferable over a `div` element with a role of button, as it provides inherent functionality and accessibility features without the need for extra markup.
# Aria Label
- `aria-label` is also one of the HTML attributes that improves the accessibility for users who use screen readers.
- It provides a way to define a string that serves as an accessible name for an element when the default accessible name is either missing or inadequate.

## Purpose of Aria Label
1. **Providing Accessible Names:** 
	- The `aria-label` attribute allows developers to specify a text label for elements that may not have a visible label in the user interface.
	- It is specially useful for buttons or links that contain only icons or other non-textual content.
	- **For example,** a button with only an SVG can use `aria-label` attribute to convey what its function is to screen readers, making it more accessible.
2. **Replacing Existing Labels:**
	- In cases where a visible label is present but does not clearly specify the the element's function, `aria-label` can be used to specify a more accurate description without altering the text.
3. **Compatibility with Various Elements:**
	- `aria-label` is compatible with most of the HTML elements.
	- However, it may not work well with inline structural roles, such as `<span>` or `<p>`.

**For example:**
```HTML
<button aria-label="Open settings" onclick="openSettings()">⚙️</button>
```

**Best Practices:**
- **Avoid Overuse:** It is recommended to provide accurate visible [[Label]] wherever possible. This ensures that all users including those who do not use assistive technologies have the access to all the important information.
- **Use in Combination with Other Attributes:** If an element already has a visible label, it is unnecessary to use `aria-label` as it could create confusion since it will take precedence over the visible label.
- **Consider Visibility:** Since the content of `aria-label` is not visible on the screen, it is important to ensure that all the important information is visible on the screen.
