[[CSS]] page layouts can be used to specify the positioning of the [[HTML]] elements in a web page. They are positioned relative to various factors such as their default position in the normal flow layout, the position of the other elements around them, their parent container and the viewport / window.
### Normal Flow
Normal flow layout is the default positioning of the HTML elements that the browser lays out. It is the way the browser positions the HTML block and inline elements before changing the layout explicitly.
For example:
```HTML
<p>I love my cat.</p>

<ul>
  <li>Buy cat food</li>
  <li>Exercise</li>
  <li>Cheer up friend</li>
</ul>

<p>The end!</p>

```
By default flow layout, the webpage will look something like this:

![[Normal Flow layout.png | 300]]
In this layout the elements are displayed in the exact order they are written in the HTML document.
>[!note]
>The direction in which block-level elements are laid down is called the **Block Direction**. 
>In English where the writing mode is horizontal, the Block direction will run vertically.
>In languages such as Japanese where the writing mode is vertical, the Block direction will be horizontal.

CSS provides various methods to alter the way elements are laid out in the layout.
* `display` property: Standard values such as `block`, `inline`, and `inline-block` can be used to change how different elements behave. There are also different layout values such as CSS Grid and Flexbox that governs how child elements will be laid out inside the parent element.
### CSS Floats
 `float` property: The CSS float property places the element on the left or the right side of its parent container allowing the inline elements and the text to wrap around it. In contrast of the absolute positioning, the element is removed from the normal flow but still manages to be a part of the flow. Different values of the `float` property can include:
	1. `none`: The element won't float.
	2. `left`: The element will float on the left side of the containing block.
	3. `right`: The element will float on the right side of the containing block.
	4. `inline-start`: The element must float on the start side of the containing block.
	5. `inline-end`: The element must float on the end side of its containing block.

![[float values.png | center | 550]]
>[!Note] 
>1. A floating element is one that doesn't have a float value of none.
>2. left and right floats the element on the left or the right side of the parent container respectively.
>3. inline-start and inline-end are the logical equivalent of the left and right values of float based on the writing mode.

* `position` property: It allows you to precisely control the positioning of the elements in the layout. `static` positioning is the default in normal flow. This property can have various values such as static, relative, fixed, absolute or sticky. For example, elements can be fixed to the top of the browser viewport.
### Table layout
The `table-layout` CSS property is used to lay out the cells, rows and columns of the HTML `<table>` element. The `table-layout` property may have different values which include:
1. `table-layout: auto;` It uses the automatic table layout algorithm. Most browsers use this algorithm by default. The width of the cells of the table is adjusted to fit the content.
2. `table-layout: fixed;` It uses the fixed table algorithm. It requires `width` property to be defined explicitly. If the width is set to `auto` or is undefined, the `fixed` keyword will have no effect. 
	Since the fixed table layout depends on the defined width property and not on the contents of the cells, it is faster than the automatic layout algorithm.
### Multi-column layout
In this layout the content is broken apart and laid out in multiple columns across the webpage like that of a newspaper. 
### Flexbox layout
Flexbox is short for Flexible Box Layout CSS module. It is used to lay things in a single column or a row. It uses the display property on a parent element set to `display: flex;` after which the direct child elements of the parent element become flex items.
For example:
```HTML
<head?>
	<style>
		.wrapper {
			display: flex;
		}
	</style>
</head>
<body>
	<div class="wrapper">
		<div class="box1">One</div>
		<div class="box2">Two</div>
		<div class="box3">Three</div>
	</div>
```
![[Flexbox layout_CSS.png]]
### Grid Layout
While flexbox is designed for 1-D layout, grid layout can arrange the elements in 2-D, that is, rows and columns.
To change the layout to grid layout: `display: grid;` or `display: inline-grid;`
#### Grid Elements
A grid layout consists of a parent element and one or more child elements. **For example:**
```HTML
<div class="grid-container">  
  <div class="grid-item">1</div>  
  <div class="grid-item">2</div>  
  <div class="grid-item">3</div>  
  <div class="grid-item">4</div>  
  <div class="grid-item">5</div>  
  <div class="grid-item">6</div>  
  <div class="grid-item">7</div>  
  <div class="grid-item">8</div>  
  <div class="grid-item">9</div>  
</div>
```
![[Grid Layout_CSS.png | center]]
All direct children of the grid container automatically become grid items.
#### Grid gaps: 
The spaces between the column and rows are called gaps.
![[Grid Layout Gaps_CSS.png | center]]
The gaps can be adjusted using one of the following properties:
* `column-gap`: sets the gap between the columns.
* `row-gap`: sets the gap between the rows
* `gap`: shorthand property used for setting the gap of both row and column
**For example:** 
```CSS
/* sets the value of row-gap as 50 px and column-gap as 100px */
gap: 50px 100px;

/* sets the value of both row and column gap as 50pc */
gap: 50px;
```
#### Grid Lines
Lines between grid items are called grid lines. 
![[Grid Layout Grid Lines_CSS.png | center]]
While placing an item in a grid container, we can refer to these line numbers. **For example:**
```CSS
/* place a grid item at column line 1, and let it end on column line 3 */
.item {
	grid-column-start: 1;
	grid-column-end: 3;
}
```
![[Grid Layout Grid item placement_CSS.png | center]]
Same can be done with the rows by setting the values for `grid-row-start` and `grid-row-end`
#### CSS Grid Properties

| Property   | Description                                          |
| ---------- | ---------------------------------------------------- |
| column-gap | Specifies the gap between the columns                |
| gap        | shorthand property for row and column gap properties |
| grid       |                                                      |
Source article: https://www.w3schools.com/css/css_grid.asp