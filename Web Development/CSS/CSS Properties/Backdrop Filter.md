- `backdrop-filter` allows developers to apply graphical effects to the area behind an element.
- It is useful for achieving effects like blur, color shifts on background without needing to manipulate the background image directly.
- As the name suggests, it applies effects to the backdrop of an element. It affects what is visible behind that element.
- The element itself needs have some level of transparency, otherwise, the backdrop will not be visible.
- It follows the following syntax:
```CSS
backdrop-filter: none | filter-function;
```
# Property Values
The `backdrop-filter` can take several values including none and various filter function.
- `none`: It is the default value. No filter is applied to the backdrop.
- `blur(<length>)`: Applies a Gaussian Blur.
- `brightness(<percentage>)`: Adjusts brightness.
- `contrast(<percentage>)`: Adjusts contrast.
- `drop-shadoww(<offset-x> <offset-y> <blur-radius> <color>)`: Applies a shadow effect.
- `grayscale(<percentage>)`: Converts the backdrop to grayscale.
- `hue-rotate(<angle>)`: Rotates the hue of the colors.
- `invert(<percentage>)`: Inverts colors.
- `opacity(<percentage>)`: Adjusts the opacity.
- `saturate(<percentage>)`: Adjusts saturation.
- `sepia(<percentage>)`: Applies a sepia tone.
# Key Features
- **Graphical Effects:** Common effects include blurring, brightness adjustments, contrast modifications, color manipulation.
- **Transparent Backgrounds:** The element must be at least partially transparent for the `backdrop-filter` to take effect.

> Check for proper Browser support and make sure to implement some fallback system. 

