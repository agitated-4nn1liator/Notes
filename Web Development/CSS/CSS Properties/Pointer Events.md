- `pointer-events` in CSS is used to control how an element behaves to pointer events, such as mouse clicks, hovers and touch interactions.
- It is useful to manage user interaction on the web page.
- The syntax for `pointer-events` is as follows:
```CSS
pointer-events: auto | none | inherit | initial;
```
where, 
- `auto`: It is the default value. The element behaves normally to pointer events like clicks and hovers.
- `none`: It makes it so that the element does not respond to any pointer events. This means that mouse clicks or hover will not affect the element, and events will pass through to elements beneath it. It is useful when we need to **hide some element and make it inaccessible to the user**.
- `inherit`: The element inherits the value from its parent element.
- `initial`: Sets the property to its default value(`auto`).
# SVG Specific Values
Apart from the above values, `pointer-events` also provide several functionalities for SVG(Scalable Vector Graphics). These values include:
1. `visiblePainted`
- It allows the element to be the target of pointer events only when the mouse cursor is over the pointed area(the fill or the stroke) of the element.
- If the fill or stroke is set to none, the element will not respond to pointer events.
- It is useful for ensuring that only parts of the SVG that are visually represented can be interacted with.
2. `visibleFill`
- The element can only receive pointer events when the mouse cursor is over its fill area.
- If the fill is set to none, it will not respond to any pointer events, regardless of whether the stroke exists.
- This is useful in cases when you want to restrict interactions strictly to the filled area of a shape.
3. `visibleStroke`
- It is similar to `visibleFill`. It allows pointer events only when the cursor is over the stroke(outline) of the element.
- If stroke is set to none, pointer events will not be triggered.
- It is ideal for situations where interactions should occur only on borders of shapes, like buttons or outlines.
4. `visible`
- The element can receive pointer events if it is visible and the cursor is over its fill or stroke area.
- It does not consider whether the stroke or fill is set to none.
- It is useful for interactive elements where both filled and stroked areas should trigger events.
5. `painted`
- This value allows pointer events only when the cursor is over either the fill or stroke area, but only if those properties are set to values other than `none`. 
- The visibility property does not affect event processing.
- It provides a more restrictive interaction model compared to `visiblePainted`, ensuring that interactions only occur on visually represented parts.
6. `fill`
- The element can receive pointer events only when the cursor is over its fill area. 
- Like `visibleFill`, if there’s no fill, it won’t respond.
- This is particularly useful for interactive graphics where actions should be limited to filled areas.
7. `stroke`
- Pointer events are allowed only when the cursor is over the stroke area of an element. 
- If there’s no stroke, it won’t respond.
 -  Ideal for cases where actions should be limited strictly to outlines.
8. `bounding-box`
- This value allows pointer events when the cursor is anywhere within the bounding box of the element, regardless of whether it overlaps with painted areas or not.
- Useful for larger interactive areas around small visual elements, making it easier for users to interact without needing precise clicks.
9. `all`
- The element can receive pointer events when the cursor is anywhere over it, including both fill and stroke areas, regardless of their visibility or whether they are set to `none`.
- This value is useful for making entire elements interactive without restrictions based on their visual properties.
10. `none`
- The element will never be a target for pointer events. However, if child elements have their own pointer-events settings, they may still respond.
- This is useful for overlays or decorative elements that should not interfere with underlying interactive content.
