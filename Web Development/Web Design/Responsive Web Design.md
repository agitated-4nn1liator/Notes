Choice of CSS units plays a crucial role in deciding how the webpage will scale depending on different screen sizes.
> Responsive web design principles need to be applied from the very beginning of the project.
# CSS Units
## `em` Units
**Definition:** Relative to the font-size of its parent element.
**Use Cases:** Ideal for creating layouts where elements need to maintain relative sizes to their parent elements.
## `rem` Units
**Definition:** Also known as Root `em` units, sets the size relative to the root element's (`<html>`) font size. This provides a consistent reference point for the entire document.
> It stands for root element's font size.
> If we do not specify the font size of the root element, which is `<html>`, then it will use the default font-size of the browser.
> Therefore, in that case, `1 rem` = `16 px`. This is the default value unless overridden.

**Use Cases:** Useful for defining sizes that are consistent throughout the document, regardless of the parent element's font size.
**Example:** 
```CSS
html {
     font-size: 16px;
}

.child {
     font-size: 2rem; /* 32px */
}
```
- Always define the value of `1 rem` using `html` selector in the CSS file.
- In the above example, `1 rem` = `16 px`.
- To create a more responsive layout, do not use pixels. Use percentages instead.
- To specify the value of `1 rem`, you can use `font-size: 62.5%;`. This will set the `font-size` of the `html` to the 62.5% of whatever the user's browser default font size is.
## Viewport Units
The different viewport units are:
* `vw`: 1% of viewport's width
* `vh`: 1% of viewport's height
* `vmin`: 1% of the smaller dimension among viewport's width and height
* `vmax`: 1% of the larger dimension among viewport's width and height
**Use Cases:** Perfect for creating designs that scale according to the viewport's size ensuring the elements maintain their proportions.
## Percentage Units
**Definition:** They set the size of an element relative to the parent container's size.
**Use Cases:** Ideal for creating fluid layouts where elements need to scale with their parent elements.
# Responsive Web Design Principles
## What is Responsive Design?
- Design technique to make a webpage adjust its layout and visual style to any possible screen size (window or viewport size).
- In practice, this means that responsive design makes websites usable on all devices, such as desktop computers, tablets, and mobile phones.
- It's a set of practices, not a separate technology. It's all just CSS.
## Responsive Design Ingredients
### Fluid Layouts
- To allow webpage to adapt to the current viewport width (or even height).
- Use `%` (or `vh` / `vw`) units instead of `px` for elements that should adapt to viewport (usually layout).
- Use `max-width` instead of `width`.
### Responsive Units
- Use `rem` instead of `px` for most lengths.
- To make it easy to scale the entire layout down (or up) automatically.
- **Helpful Trick:** setting `1 rem` to `10 px` for easy calculations.
### Flexible Images
- By default, images don't scale automatically as we change the viewport, so we need to fix that.
- Always use `%` for image dimensions, together with the `max-width` property.
### Media Queries
- They bring responsive sites to life.
- To change CSS styles on certain viewport widths (called breakpoints).
- They are not useful on their own. We need to be using the fluid layouts from the very beginning of the project.
## Different Approaches for Responsive Design
### Desktop-First Approach
- Start writing CSS for the desktop: large screen.
- Then, media queries shrink design to smaller screens.
### Mobile-First Approach
- Start writing CSS for mobile devices: small screen.
- Then, media queries expand design to a large screen.
- Forces us to reduce websites and apps to the absolute essentials.
# `max-width` property
- It specifies the maximum width of an element.
- When the viewport is larger than `max-width`, the element occupies the specified width.
- If the viewport becomes smaller then the specified `max-width`, the element takes up the 100% width of its parent container.
# Media Queries
- They are a crucial component for a responsive web design, allowing developers apply different styles based on the characteristics oof the device displaying the content.
- It enables conditional styling based on specific criteria.
- The syntax of media queries include using the `@media` rule which can include one or more media features that evaluate to either true or false.
**For example:**
```CSS
@media media-type and (media-feature) {
	/* CSS rules */
}
```
**Components:**
- **Media Type:** It defines the type of device for which the styles are intended. Common types include `all` for all devices, `screen` for computer screen, tablets, smartphones, etc. and `print` for printed documents.
- **Media Features:** These specify conditions that must be met for the styles within the media query to apply. Examples include `width` and `height` which specify the dimensions of the viewport, `oientation` which defines whether the device is in landscape or portrait mode, and `resolution` which defines the pixel density of the device.
- **Logical Operators:** Media queries can also combine logical operators to combine conditions such as `and`, `or`, and `not`.
## How Media Queries Work (With Max-Width)
In desktop first strategy of building websites, we use media queries with `max-width`.
However, in mobile first approach, we use `min-width`.
**For example:**
```CSS
@media (max-width: 600px) {
	/* CSS rule */
}
```
> The above rule checks `width <= 600px`.
> And only if the condition evaluates to true, will the rules inside of the media query be applied.

>[!Note]
>All the code outside of the media query will still apply.
>You can think of media queries as tools that allow styling of elements at certain viewport widths.
>We should also keep the queries to a minimum.
>It is not a good thing to add 15 or 20 media queries.

>[!Important]
>For media queries to work perfectly and also reduce the amount of code inside the queries, it is important that you apply the responsive design elements from the very beginning of the project.
>These elements are:
>- Fluid Grids
>- Responsive Images
>- Responsive Units

![[mediaQueries.png | center]]
In this example, at `400px` both media queries will apply.
- In case of conflicting CSS rules, the one that appears last in the code will apply.
## Required Meta Tag
For out media queries to work as intended, we need to include the following code in the `<head>` of the HTML document.
```HTML
<head>
	<meta name="viewport" content="width=device-width, initial-scale=1.0" />
</head>
```
- The above element is an essential in responsive web design.
- It instructs browsers on how to control the dimensions and scaling of the web page according to the device's display size.

>The `<meta>` tag is used to define [[Metadata]] about an HTML document. 
>Metadata is data (information) about the data. It is always written inside the `<head>` element and is typically used to specify character set, page description, keywords, author of the document, and viewport settings.
>It is not displayed on the page, but can be parsed by the machine.

`width=device-width`
- It makes the width of the viewport match the width of the device's screen.
- It ensures that the webpage is displayed at a size that is appropriate for the device, preventing horizontal scrolling and ensuring that content fits well within the visible area.

`initial-scale=1.0`
- It specifies the initial zoom-level when the page is first loaded.
- In this case, it is set to 100%.
- It means that the page will be displayed at the actual size, without any zooming applied.
# Breakpoints
- They are the viewport widths at which we want our design to change.
- In other words, they are the pixel values that we put inside our media queries.
## Strategies For Selecting Breakpoints
- We should not base our breakpoints based on popular devices.
- It is always a good practice to base the values of breakpoints on screen width ranges.
- We can also look at the design as the screen size changes and introduce a breakpoint where the design breaks.
![[selectingBreakpoints.png | center]]
- In media queries, `rem` and `em` do not depend on HTML font-size. Instead, `1rem = 1em = 16px (Default browser settings)`.
- We should also avoid using `rem` unit in media queries as it can introduce some bugs.
- Instead, it is recommended to use the `em` unit.
