**Extension:** styleSheet.css
* It's all about adding style to HTML webpages.
* Stands for Cascading Style Sheets.
* It describes the visual style and presentation of the content written in HTML.
* It consists of countless properties that developers use to format the content. Such properties include about font, text, spacing, layout, etc.

**Declaration Block in CSS:** 
1. The declaration block contains one or more declarations separated by semicolons.
2. Each declaration includes a property name and a value separated by a colon.
3. A CSS declaration / style always ends with a semicolon.
4. The declaration block is surrounded by curly braces with usually a selector attached to it at the beginning over which the rule will be applied.
5. The selector along with the declaration block is known as a CSS rule.
Example of a basic CSS rule:
```CSS
h1 {
	color: blue;
	text-align: center;
	font-size: 20px;
}
```
**Explanation of the code:** 
* `h1` is the selector for the following declaration block.
* `color: blue;` is the declaration / style, where `color` is the property and `blue` is the value.
---
There are three ways a CSS code can be written:
1. Inline
2. Internal
3. External
#### Inline CSS
It is the technique to define a single element with the CSS rule in an HTML document. This means we can write the CSS code inside the element in the HTML doc.
**Attribute used:** `style` attribute can be used inside the opening tag of the element in the HTML doc to define a CSS rule for that element.
For example;
```HTML
<h1 style = "color: blue">DummyText</h1>
```
>This approach is not recommended because the CSS rules tend to be quite lengthy and it reduces the readability of the code.
---
#### Internal CSS
Internal CSS is used to add the CSS rules to HTML document directly. It helps to design the layout of a single HTML webpage and change the design of the webpage in that single HTML document.
**`<style></style>` element:** This element is used for internal CSS inside the `<head></head>` element.
For example;
```HTML
<!DOCTYPE html>
<html lang = "en">
	<head>
		<meta charset = "UTF-8"/>
		<style> 
			h1{
				color: blue;
				}
		</style>
	</head>
</html>
```
>This format is also not recommended for large CSS files as it will clutter the HTML document and ultimately reduce the readability of the code.
---
#### External CSS
It is a form of styling of webpages that allows us to add styling to multiple web pages at a time. The external CSS is always written in a separate file and is saved with the `.css` extension which is further linked with the HTML documents that needs to be styled in that manner.

##### Linking the HTML and CSS documents together:
**Element used:** `<link>`
* `<link>` element is used to link the two documents together.
* It defines the relationship between the current document and the external resource.
* `<link>` tag is most often used to link to the external stylesheet or to add a [[Favicon]] to your website.
* `<link>` element is an empty element so it contains attributes only. It doesn't have a closing tag.
**Attributes used:** 
1. `href`: to specify the stylesheet location. It takes the name of the stylesheet, if the stylesheet is in the same directory and the link of the stylesheet if it's in a different directory.
2. `rel`: It specifies the relationship between the current document and the linked document. `href` attribute needs to be present for `rel` attribute to be used.
```HTML
<head>
	<link href = "style.css" rel = "stylesheet"/>
</head>
```
> **Note:** 
> 1. Internal CSS can only style one HTML web page.
> 2. External CSS can be used to style multiple HTML webpages with the same CSS applying to each one.
---
### Some more font properties inside a CSS declaration
1. `font-size`: specifies the size of text. For example, `font-size: 26px;`
2. `font-family`:  specifies the [[Fonts]] for elements. It can hold several font for an element as  a "fallback system". If the browser doesn't support the first font, it tries the next font. There are two major types of family name:
	1. `family-name`: The name of a font family. For example, "times", "courier", "arial", etc.
	2. `generic-family`: The name of a generic family. For example, "serif", "sans-serif", "cursive", "fantasy", "monospace", etc.
Example of font-family property:
```CSS
font-family: "Times New Roman", Times, Serif;
font-family: Arial, Helvetica, sans-serif;
```
3. `text-transform`: controls the capitalization of the text. 
For example, `text-transform: uppercase;`
4. `font-style`: controls whether a font should be stylized with a normal, *italic*, or oblique face from its font-family (*see in [[Fonts]] for more details*). For example, `font-style: italic;`
5. `line-height`: controls the spacing between the lines. By default, it's 1. For example, `line-height: 1.5;` means the spacing will be 1.5 times of the font size.
> In list-items of HTML, the default size of the text is 16px.
---
6. `text-decoration`: This property specifies the decoration added to the text. This is also a shorthand property which means it is used to style different properties of the element at once. It is shorthand for following properties:
* text-decoration-line (required). Possible values include overline, line-through, underline or underline overline.
* text-decoration-color
* text-decoration-style
* text-decoration-thickness
```CSS
text-decoration: line color style thickness;

/* For Example */
text-decoration: underline dotted orangered; 
```

7. `letter-spacing`: The `letter-spacing` property increases or decreases the space between characters in a text.
* **Default value:** normal
* This property can be inherited from parent elements to child elements.
**Allowed Values:**
* normal or specified length: Defines normal space between characters. This the default value for this property. For example:
```CSS
p {
	letter-spacing: normal;
}
h1 {
	letter-spacing: 5px;
}
/* Negative values are also allowed. This brings the letters closer. */
h2 {
	letter-spacing: -1px;
}
div {
	letter-spacing: 1cm;
}
```
We can also set it to `initial` or `inherit`.
8. `text-align`: It specifies the horizontal alignment of the text in an element. The default value of this property is left if the direction is left-to-right and right if the direction is right-to left.
* This property is also inheritable.
* The syntax of `text-align` is `text-align: left|right|center|justify|initial|inherit;`
## Combining Selectors
Sometimes, it gets a little repetitive for CSS styles/declarations. Therefore, we group the selectors to apply same properties to all of them. This is achieved in two ways:
1. **List selector:** The CSS **selector list** (`,`) selects all the matching nodes. A selector list is a comma-separated list of selectors. For example:
```CSS
h1, h2, h3, h4, p, li{
	font-family: sans-serif;
}
```
The above rule will be applied to all `h1, h2, h3, h4, p and li` elements.

2. **Descendent selector:** It is a way to select the elements that are located somewhere underneath the other elements according to the tree structure of the webpage.
For example:
```CSS
footer p {
	font-size: 16px;
}
```
This will select all the paragraph elements of the webpage that are located inside of the footer element.
> [!info]
> It is possible to create nested descendent selectors. For example,
> ```CSS
> article header p{
> 	font-style: italic;
> }
> ```

## Classes and ID selectors
`id`: The `id` attribute specifies a unique id for an HTML element. The `id` is mostly used to point to a specific style in a stylesheet, and by JS to manipulate the element with the specific id.
`#` in CSS is known as the ID selector.
For example:
```HTML
<!---HTML doc --->
<p id = "author">This is the author.</p>

/*CSS style*/
#author{
	font-style: italic;
}
```
>Id names are unique to the element. We aren't allowed to repeat the id names. It would be invalid HTML.

>[!info]
> For comments in HTML document:
> `<!--- your code--->`
> For comments in CSS:
> `/*your code*/`

`class`: When we need to use a name to refer to multiple HTML elements, we use classes in HTML.
The HTML `class` attribute is used to specify a class to HTML element. Multiple HTML elements can share the same class. `.` in CSS is known as the class selector.
```HTML
<!--- HTML doc--->
<p class = "related">Paragraph Content</p>
<p class = "related">Paragraph Content</p>
<p class = "related">Paragraph Content</p>

/* CSS style */
.related {
	font-size: 18px;
	font-weight: bold;
}
```
**Code Explanation:** `.` in the CSS stylesheet is called the class selector. It will select all elements with `related` class in HTML document and the same style will be applied to the elements having the same class name.
## CSS Attribute Selectors
To style HTML elements having specific attributes and their values, following attribute selectors can be used.
1.  **`[attribute]` selector:** The `[attribute]` selector is used to select element with a specified attribute.
For example,
```CSS
a[target] {
	/* code */
}
```
The above code will select all the `<a>` elements with a target attribute.

2.  **`[attribute = "value"]` selector:** The `[attribute = "value"]` selector is used to select elements with a specific attribute and value. 
**For example:**
```CSS
a[target = "blank"] {
	/* code */
}
```
The above selector will select all the `<a>` elements with target attributes being set to blank.
* **`[attribute ~= "value"]` selector:** The `[attribute ~= "value"]` selector is used to select elements with an attribute value containing a specified word. 
**For example:** 
```CSS
[title ~= "flower"] {
	/* code */
}
```
The above code will select all elements with a title attribute that contain a space-separated list of words, in this case that word is flower. It will select elements with title attribute that may contain "flower", "summer flower", "flower new" but not "my-flower" or "flowers".

3.  **`[attribute |= "value"]` selector:** The `[attribute |= "value"]` selector is used to select the elements whose values can be exactly the specified value or the value followed by a hyphen.
**For example:**
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style>
			[class|="top"] {
			  background: yellow;
			}
		</style>
	</head>
	<body>
		<h1 class="top-header">Rule will apply</h1>
		<p class="top-Text">Rule will apply</p>
		<p class="topcontent">Rule will not apply</p>
		<p class="Text-top">Rule will not apply</p>
	</body>
</html>
```
**Code explanation:** 
* `[class |= "top"]` will select elements with the classes `top-header` and `top-text`.
* However, `[class |= "top"]` will not select the elements with the classes `topcontent` and `Text-top`.
* The `[attribute |= "value"]` will select the elements that contains the value or the value followed by a hyphen, that is, `value-`.
4. **`[attribute ^= "value"]` selector:** The `[attribute ^= "value"]` selector will select all the elements that have the attribute whose value starts with the specified value.
**For example:**
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style>
			[class|="top"] {
			  background: yellow;
			}
		</style>
	</head>
	<body>
		<h1 class="top-header">Rule will apply</h1>
		<p class="top-Text">Rule will apply</p>
		<p class="topcontent">Rule will apply</p>
		<p class="Text-top">Rule will not apply</p>
	</body>
</html>
```
**Note:** The value doesn't have to be the whole word. For example, in the above code if instead of `[class |= "top]` we use `[class |= "to"]` the result will be same as the values start with `to`. However, this will too not select the `<p>` element with `Text-top`class because it doesn't start with `to`.
5. **`[attribute $= "value"]` selector:** This selector will select all the elements that contain the specified attribute whose value ends with the specified value.
**For example:** 
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style> 
			[class$="test"] {
			  background: yellow;
			}
		</style>
	</head>
	<body>
		<div class="first_test">Rule will apply.</div>
		<div class="second">Rule won't apply.</div>
		<div class="my-test">Rule will apply.</div>
		<p class="mytest">Rule will apply.</p>
	</body>
</html>
```
> **Note:** In this case as well, the value needs not to be the whole word. If instead of test, we use `est` the result will be the same.

6. **`[attribute *= "value"]` selector:** This selector will select all the elements that contain the specified attribute that contain the specified value exactly in it. Here as well, the value needs not to be the whole word.
**For example:**
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style> 
			[class *= "es"] {
			  background: yellow;
			}
		</style>
	</head>
	<body>
		<div class="first_test">Rule will apply.</div>
		<div class="second">Rule won't apply.</div>
		<div class="my-test">Rule will apply.</div>
		<p class="mytest">Rule will apply.</p>
	</body>
</html>
```
## Adjacent element selector / Sibling selector
A sibling element is an element that is part of the same parent element. An adjacent sibling is the very next element (sibling).
**For example:**
![[sibling-element-selector_CSS.png | center]]
```CSS
h3+p {
	/*code*/
}
```
This will select the `<p>` elements that have `<h3>` as a sibling (both have same parent) and comes exactly after `<h3>`.
## CSS list properties
* `list-style`: It controls how the points in a list will appear. It can be applied to `<ol>`, `<ul>`, `<li>` tags.
```CSS
ul {
	list-style: none;
}
```
**Code Explanation:** The above CSS rule will not display any points or numbers of the list. For example:
> Before applying the rule:
> ```
> This is an ordered list:
> 	1. First item
> 	2. Second item
> 	3. Third item
>```
>After applying the rule:
>```
>This is an ordered list:
>	First item
>	Second item 
>	Third item
## CSS cursor property
The CSS `cursor` property specifies the mouse cursor to be displayed when pointing over an element.
* Default value: auto
* Inheritable
```CSS
div {
	cursor: auto;
}
```
There are a bunch of different values for this property:
![[Cursor Property_CSS.jpg | center]]
## Working with Colors

![[Working with Colors_CSS.png | center]]

### Defining colors in CSS
Different notations can be used define colors in CSS which are as follows:
1. **RGB / RGBA Notation:** 
> `R` takes the value of the red color.
> `G` will take the value of green and `B` will take that of blue.
> Here, `a` stands for Alpha, which controls the transparency of the color applied.
```CSS
rgb(R, G, B) 
	or
rgba(R, G, B, alpha)
```

For example, to apply the <span style = "color: rgb(0, 255, 255)">cyan</span> color:
```CSS
rgb(0, 255, 255) or
rgba(0, 255, 255, 0.3)
```
To apply the color <span style = "color: rgb(244, 179, 63)">orange</span>:
```CSS
rgb(244, 179, 63) or
rgba(244, 179, 63, 0.7)
```
> We can also use the color picker of VS Code to generate the numbers for the color.

2. **Hexadecimal Notation:** 
Instead of using a scale of 0 to 255, we go from 0 to ff (255 in hexadecimal numbers).

**For example:** 
The notation is `#RGB`: R, G, B (values ranging from 00 to ff)

For <span style = "color: #0ff">cyan</span>:
R ->  0  -> 00
G -> 255 -> ff
B -> 255 -> ff
Therefore, the hexadecimal notation of cyan would be:
`color: #00ffff`

For color <span style = "color: #f4b33f">orange</span>, the hexadecimal representation would be:
`color: #f4b33f`

>[!info]
>**Shorthand representation:** We use shorthand representation of colors when the values in hexadecimal notation are identical pairs. For example:
> cyan is `#00ffff`. The shorthand representation of it would be `color: #0ff`.

>**Note:** Hexadecimal notations don't have any parameters that can control the transparency of the color applied. To do that, we have to use RGBA notation.

### Shades of Grey
* When the colors in all the three channels are same, we get a grey.
* There are a total of 256 pure greys to choose from.

**For example:**
* `rgb(0, 0, 0)` / `#000000` / `#000` represents <span style = "color: black">black</span>.
* `rgb(69, 69, 69)` / `#444444` / `#444` represents <span style = "color: #444">grey</span> used in texts.
* `rgb(255, 255, 255)` / `#ffffff` / `#fff` represents white.
### Background color property
`background-color: #f7f7f7`

## Adding Borders
**Property used:** `border:`
`border`property uses multiple values. And since it is used to define multiple properties at once, it is also called a shorthand property. It is defined as `border: width style color;`
For example, `border: 5px solid #1098ad;`
* Different styles can be defined for this property such as dotted, dashed, etc.
* There are different variants of this property such as `border-top`, `border-bottom`, `border-left` and `border-right`.
## Pseudo-classes
A CSS pseudo-class is a keyword added to a selector that specifies a special state of the selected element. **For example:** `:hover`, it can be used to specify the state when the user's pointer hovers over the element. 
```CSS
button: hover {
	color: blue;
}
```
* The element that the pseudo-class is attached to is defined as the anchor element.
* In the above example, the button is the anchor element.
```CSS
li: first-child {
	font-weight: bold;
}
```
* This block will select all the first children of the `<li>` element. 
* We can also create functional pseudo-classes. This means we can pass parameters to the pseudo-classes. **For example:** `:nth-child(parameter)`
```CSS
/* Sets the color of 2nd child element of the <li> element to red */
li: nth-child(2) {
	color: red;
}
/* Selects every odd or even child element of the parent <li> element */
li: nth-child(odd) 
li: nth-child(even)
```
When we mix multiple elements inside a parent element, then pseudo-classes don't work well. They are perfect for situations when all child elements are same.
>[!note]
>It is possible to combine pseudo-classes.
>```CSS
>a:link:hover {
>	/* code */
>}

## Pseudo-elements
Pseudo-elements are used to style the specific parts of the element. For example it can be used to:
* style the first letter or line of the element.
* insert content before, or after the content of the element.
**Syntax for pseudo elements in CSS:** 
```CSS
selector::pseudo-elements{
	property:value;
}
```
There are various pseudo-elements available in CSS such as:
1. *`::first-line` pseudo-element*: 
* It is used to add a specific style to the first line of the text.
* It can only be applied to block-level elements.
2. *`::first-letter` pseudo-element*:
* It is used to add a special style to the first-letter of the text.
* This too can only be applied to the block-level elements of the text.
>**Note:**
>1. We can combine pseudo-elements with HTML classes. For example, `p.intro::first-letter`.
>2. We can combine multiple pseudo-elements.
>**For example:**
>```CSS
>	p::first-letter{
>		/*code*/	
>	}
>	p::first-line{
>		/*code*/	
>	}

3. *`::before` pseudo-element*: 
* It can be used to insert some content before the content of an HTML element which is being specified by the selector.
4. *`::after` pseudo-element*:
* It can be used to insert some content after the content of an HTML element which is being specified by the selector.
* We can create empty string by leaving the `content: " "` blank. But content property must be declared, even if it is blank.
**For example:**
```CSS
h2::after {
	content: "TOP";
	background-color: #f1e70e;
}
```
5. *`::marker` pseudo-element*:
* It selects the markers of the list-items.
**For example:**
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style>
			.myMark::marker { 
			  color: red;
			  font-size: 23px;
			}
			#thirdContent::marker {
				content: '† ';
				color: black;
			    font-size: 1.2em;
			}
		</style>
	</head>
	<body>
		<ul class = "marker">
		  <li class = "myMark">Coffee</li>
		  <li class = "myMark">Tea</li>
		  <li>Milk</li>
		</ul>
		<ol>
		  <li>First</li>
		  <li class = "myMark">Second</li>
		  <li id = "thirdContent">Third</li>
		</ol>
	</body>
</html>
```
The above code will result in:
![[marker-pseudo-element_CSS.png]]
6. *`::selection` pseudo-element*:
* It matches the content the user has selected on the web page. The CSS properties that can be applied to `::selection` are color, background, cursor and outline.
* The syntax for it is: `::selection {/*code*/}`.
>**Note:** By default any pseudo-element is an inline element.
## Styling Hyperlinks
**Note:** It's always a good practice to style hyperlinks using pseudo-classes.
For example, the order of the hyperlink CSS rules in a stylesheet must be in the following order:
```CSS
a: link {
	/* code */
}
a: visited {
	/* code */
}
a: hover {
	/* code */
}
a: active {
	/* code */
}
```

>[!info]
>1. `:link` pseudo-class represents a link that has not been visited yet by the user.
>2. `:visited` pseudo-class represents a link that has been visited by the user.
>3. `:hover` pseudo-class selects the anchor element when the user's cursor will hover over the link.
>4. `:active` pseudo-class represents a link which is being interacted with (being clicked on).

# CSS Theory #1 - Conflict Between Selectors
The conflict between selectors happen when multiple CSS rules apply to the same elements.
For example: 
```HTML
<!--- HTML code --->
<p id = "author-text" class = "author"> Jane Doe </p>
```
```CSS
/* CSS style */
.author {
	font-style: italic;
	font-size: 18px;
}
#author-text {
	font-size: 20px;
}
p, li {
	font-family: sans-serif;
	color: #444444;
	font-size: 22px;
}
```
In the above scenario, all rules will apply to the `<p>` element. But font-size declarations are conflicting, which are 18px, 20px, 22px.
### Resolving conflicting declarations
To resolve this conflict, [[CSS Specificity]] is used.
If there are two or more CSS rules pointing to the same element, the selector with the highest specificity will "win" and its declaration will be applied to that HTML element.

Every CSS selector has its place in the specificity hierarchy. There are four categories which define the specificity level of a selector:
1. **Inline styles:** For example, `<p style = "color: red">This is a paragraph</p>`
2. **Ids:** For example, `#navbar`
3. **Classes, pseudo-classes, attribute selectors:** For example, `.test`, `:hover`, `[href]` respectively.
4. **Elements and pseudo-elements:** For example, `h1`, `::hover` respectively.
#### Calculating Specificity
1. Start at 0.
2. Add 100 for each ID value.
3. Add 10 for each class, pseudo-class or attribute value.
4. Add 1 for each element or pseudo-element.
**Note:** 
* Inline styles get a specificity value of a 1000 and is always given the highest priority.
* If we use `!important` rule, it will even override the inline styles.
* The universal selector, `.`, gets a value of 0 and is usually ignored.
#### Equal Specificity
In case, the same rules are written more than once then the latest rule will be applied.
**For example:** 
```CSS
h1 {
	background-color: yellow;
	backgrouund-color: red;
}
```
In the above code, the background color for the `<h1>` will be set to red  as it is the latest CSS rule of the similar specificity for the `<h1>` element.
The following chart shows the specificity level of the various selectors in CSS:
![[CSS selector specificty_CSS.png | center]]
>Note: Many time if we have conflicting selectors with very complex structures, then most of the time the most complex rule will be applied.
### CSS !important rule
The `!important` rule in CSS is used to give a CSS property or a value more importance than normal. If we declare a CSS property `!important` it will override all the applied rules for that specific property on that element.
**For example:**
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style>
			#myid {
			  background-color: blue;
			}
			.myclass {
			  background-color: gray;
			}
			p {
			  background-color: red !important;
			}
		</style>
	</head>
	<body>
		<p>This is some text in a paragraph.</p>
		<p class="myclass">This is some text in a paragraph.</p>
		<p id="myid">This is some text in a paragraph.</p>
	</body>
</html>
```
In the above code, the background color of the `<p>` element will be set to red even though the ID selector and the class selector have more specificity value than the element selector. Since, we have declared the value inside the element selector as `!important`, it will override all other values.
>**Note:** If we have multiple selectors with different specificity values whose properties are set to `!important` for the same element, then the selector with the higher specificity declared `!important` will win. This creates a complicated stylesheet and makes debugging hard.
>Therefore, it is advised to use `!important` rule only if it's absolutely necessary.

**For example:**
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style>
			#myid {
			  background-color: blue;
			}
			.myclass {
			  background-color: gray !important;
			}
			p {
			  background-color: red !important;
			}
		</style>
	</head>
	<body>
		<p>This is some text in a paragraph.</p>
		<p class="myclass">This is some text in a paragraph.</p>
		<p id="myid">This is some text in a paragraph.</p>
	</body>
</html>
```
**Code explanation:**
In the above scenario, the `<p>` having class name `myclass` will have its background color set to gray whereas other `<p>` will have a red background color. Since the class selector and the element selectors have both their properties set as `!important`, the class selector's value will override the element selector's value as it has a higher specificity.

>[!notes]
>1. Names of classes and Ids can be same for any element.
>2. We can assign more than one class to a single element.
>**For example::**
>`<p id = "copyright" class = "copyright text">...</p>`
>The above element has an ID copyright and belongs to both copyright and text classes.

# CSS theory #2 - Inheritance and Universal selector
**[[User Agent Stylesheet]]:** It is a pre-defined set of CSS rules that are built into a web-browser which are applied to webpages automatically.
### Inheritance in CSS
A mechanism by which some child elements get their CSS properties inherited from parent element.
Not al properties get inherited. It's mostly ones related to **texts** such as: *font-family, font-size, font-weight, font-style, color, line-height, letter-spacing, text-align, text-transform, text-shadow, list-style, etc*.
> Example of CSS properties that are not inherited from parent element to child element include:
> * Border
> * Height
> * Width 
> * Margin 
> * Padding

Inheritance in CSS occurs when the value for an inheritable property is not set for the element. It goes up in its parent chain to set the property value of its parent chain.
1. `inherit`: We can enable inheritance in CSS on non-inheritable properties by using the `inherit` value.
**For example:**
```HTML
<style>
	#div1 {
		height: 100px;
		color: red;
	}
	#div1Child {
		height: inherit;
	}
</style>
<div id = "div1">
	Parent Div
	<div id = "div1Child">Child Div 1</div>
	<div id = "div2Child">Child Div 2</div>
</div>
```
**Code explanation:** Even though the height property of the parent child is inheritable, the `div1Child` will inherit the height property from its parent `<div>` element because the height value is set to inherit.

2. `initial`: Initial keyword is used to set a CSS property to its default value. It can be used on any CSS property. 
`initial` sets the property value applied to a selected element to be the same as the value set for that property of the element by the browser's default stylesheet. 
**For example:** 
```HTML
<!DOCTYPE html>
<html>
	<head>
		<style>
			div {
			  color: red;
			  border: 1px solid blue; 
			}
			h1 {
			  color: initial; 
			}
		</style>
	</head>
	<body>
		<div>
		  <h1>Initial</h1>
		  <p>Paragraph inside the div element.</p>
		</div>
	</body>
</html>
```
**Code explanation:** Child elements of `<div>` will have the color set to red except for the `<h1>`. Though it is a child element, it's color property is set to initial. This will set the color to the browser's default color for `<h1>` according to its predefined stylesheet.
### Universal Selector
* It selects all the element however, its properties don't get inherited.
* It has the lowest specificity out of all the selectors in CSS and can be easily overridden.
# CSS Box Model
* It governs how elements are displayed and sized on a webpage.
* In this model, each and every element can be seen as a rectangular box.
* Each of these boxes can have content, a border and space inside and outside of it.
	* *content*: Texts, images, etc.
	* *border*: line around the element. It is considered to be inside of an element.
	* *padding*: invisible space around the content. Still inside the element.
	* *margin*: It is the space outside of the element or between elements.
	* *fill area*: Area that gets filled with the background color or background image.

![[CSS Box Model.png | center | 400]] 


![[CSS Box Model_2.png | center | 450]]

* We can choose to specify the width and the height of the content. If we don't the Box model will imply them based on the content.
* However, unspecified or the implied sizes are not the final size of the element. Because border and padding are also taken into account.
**Final Element Width:** *border-left + padding-left + content-width + padding-right + border-right*
**Final Element Height:** *border-top + padding-top + content-height + padding-bottom + border-bottom*
> Margin isn't taken into account as it is outside of the element.
> We can specify these values using CSS properties.
> This is the default behavior of the CSS, but it can be changed.

## `box-sizing: border-box`
The default model (content-box) for Box model calculates the sizes in the following manner:
**Final element width:** right border + right padding + width + left padding + left border
**Final element height:** top border + top padding + height + bottom padding + bottom border
> While changing the default layouts, sometimes the default box model may create some problems where the widths of the elements may exceed the width of the entire page.

The above problem can be solved by using `box-sizing: border-box;`.
**Border-box model:**
![[border-box-model.png | center | 400]]
In the border-box model, the specified width and height goes all the way from one side of the border to the opposite side of the border, including padding and the content.
**Final element width:** specified width of the element
**Final element height:** height of the element
> In border-box model, if we add new paddings and borders, it will not be added to the original size of the element.
> However, specifying the padding and border will reduce the size of the inner area.

Since `box-sizing` is not a property that can be inherited, if we wish to make it the default for the page, we have to specify it in the universal selector.
## Using Margins and Paddings
### Paddings
**Example to illustrate how to add padding to an element:** 
`padding: 20px;`
There are different variations of this property such as:
* padding-left
* padding-right
* padding-top
* padding-bottom
> [!note]
> To open the Chrome Dev-tools, inspect the page.
> When we hover over an element, we can see the margin of that particular element specified by an orange color around the element.
> In dev-tools of chrome, inside styles we can see the box model representation for each element.

**Shorthand Padding property:** Padding is a shorthand property which means we can use it to give values for multiple properties of the element.
For example, `padding: 20px 40px;` will assign 
* `20 px` to padding-left and `40 px` to padding-right
* `20 px` to padding-top and `40 px` to padding-bottom
### Margins
Margins are the spaces between the elements and are outside of the element.
We can specify the values for the margin to any element. 
**For example:** 
```CSS
li: last-child {
	margin-bottom: 0;
}
```
This will assign a 0 margin to the last child element of `<li>`. While specifying 0, no unit is needed.
#### Collapsing Margins
When we have 2 margins that occupy the same space, only one of them will be visible on the page. It is usually the larger one.
**For example:**
```CSS
p {
	margin-bottom: 20px;
}
h3 {
	margin-top: 40px;
}
```
In this scenario, the margin-top of `40 px` will be applied as it encompasses the margin-bottom of `20 px` on `<p>`.
### Global Reset
To avoid inconsistencies in different web browsers, it is necessary to reset the styles. This will avoid defaulting to the browser's pre-defined styles which differs from browser to browser.
To do a global reset of margins, we can use the following snippet:
```CSS
* {
	margin: 0;
	padding: 0;
}
```
> [!tip]
> 1. It is important to do a global reset of the page to avoid inconsistencies among various web browsers.
> 2. After global reset, there will be no spaces in between the elements. Then, we will have to specify the margins ourselves.
> 3. It is always a good practice to add either bottom spaces or top spaces (bottom spaces are preferred) and not mix the both. It will be confusing.
> 4. Use either `margin-top` or `margin-bottom`.

## Adding Dimensions
* We can add dimensions using the height and width properties.
* If the dimensions are specified in the HTML then using...
```CSS
width: 400px;
height: auto;
```
...will maintain the the aspect ration specified in HTML for that element.
* If the dimensions are not specified in HTML then using `width: 400px;` will automatically adjust the height of the element to maintain its aspect ratio.
## Centering the Page
To center a page every element of the page should be inside of a container. The container doesn't need to have a special meaning (no need of semantic HTML).
For example:
```HTML
<head>
	<style>
		.container {
			max-width: 960px;
			margin: auto;
		}
</head>
<body>
	<div class = "container">
		<!--- code --->
	</div>
</body>
```
Setting the margin to auto will automatically set the margin according to the size of the viewport of browser. 
We use `max-width` property to define the maximum width of an element . If the content inside the container is larger than the maximum width, it will automatically change the height of the element. If the content will be smaller than the maximum width, it will have no effect.
> The `max-width` property prevents the value of the `width` property from becoming larger than the `max-width` property.
> The `max-width` property overrides the `width` property.
> The child element can never be larger than the parent element.

>[!info]
>**Padding:** when we have to add space inside of an element.
>**Margin:** when we have to add space outside of an element.
# CSS Theory #4 - Types of Boxes
### Inline boxes / elements:
* Boxes that occupy exactly the space that they need are called inline boxes. For example, images, anchors, `<strong>`, `<em>`, button, etc.
* They don't start on a new line and only takes up as much width as necessary.
* They don't cause any line breaks before or after the element.
* Height and width of the box model don't apply to inline elements. This means that inline elements don't have top and bottom margin.
* Paddings and margins are applied only horizontally (left and right).
* Using CSS `display: inline;` property, any block-level element can be changed into an inline element. 
### Block-level boxes / elements:
* Boxes that occupy the width of their container elements are block-level boxes. They also create a line break after them.
* A block-level element always starts on a new line and the browsers automatically add a margin before and after the element, unless explicitly specified in the CSS.
* Elements are formatted visually as blocks.
* They occupy 100% of the parent element's width, no matter the content.
* They are stacked vertically by default, one after another.
* Default block-level elements include `<body>`, `<main>`, `<header>`, `<footer>`, `<nav>`, `<aside>`, `<div>`, `<h1....h6>`, `<p>`, `<ul>`, `<ol>`, `<li>`, etc.
* Using CSS `display: block;` property, any inline element can be converted into a block-level element.
### Inline-Block boxes
* They look like inline from the outside but behave like block from the inside.
* occupies only content space
* causes no line breaks
* Box model applies as it does for the block-level boxes.
* Using `display: inline-block;` any element can be converted to act like inline-block boxes.

![[Different boxes in HTML.png | center | 500]]
>[!notes]
>1. Images are actually inline elements but they behave like inline-block elements.
>2. Since they are not inline, we can set the values of height and width of the images.
>3. And since they are inline, they can be stacked together in a single line. They do not start from a new line.

# Positioning of Elements
**There are different [[CSS Layouts]] such as:**
1. Normal Flow layout
2. Flexbox layout
3. Grid layout
4. Floats layout
5. Table Layout
6. Multiple-column layout
#### Normal Flow
Normal Flow / Flow layout is the way that the block and inline elements are displayed before any changes to the layout are made. 
* This is the default positioning.
* Elements are "in flow".
* Elements are simply laid out according to their order in the HTML code.
* It is achieved by using `position: relative;`
### Property used for positioning
**Property used:** `position:`
The `position` property specifies the type of positioning method to be used for an element. 
There are 5 different values for positioning property in CSS:
* static
* relative
* fixed 
* absolute
* sticky
#### Static positioning
HTML elements are statically positioned by default.
Static positioned elements are not affected by top, bottom, right or left properties.
`position: static;` for elements do not position them in any special way and they remain in flow of the page.
#### Relative Positioning
An element with `position: relative;` is positioned relatively from its normal position.
Setting the top, bottom, right or left properties will make the element to be adjusted from its original position. 
Any gap left by the element after the offset will not be filled by other elements.
**For example:**
```CSS
div.relative {  
	position: relative;  
	left: 30px;  
	border: 3px solid #73AD21;
}
```
This will result in the element being shifted `30px` while leaving a gap of `30px` in the left.
#### Fixed Positioning
An element with `position: fixed;` will be positioned relative to the viewport. This means that the element will always remain in the same place even if the page is scrolled. 
The top, bottom, right and left properties can be used to set the offset of the element.
>**Note:** Unlike relatively placed elements, a fixed element doesn't leave a gap where the element would have been placed otherwise.

```CSS
div.fixed {  
	position: fixed;  
	bottom: 0;  
	right: 0;  
	width: 300px;  
	border: 3px solid #73AD21;
}
```
This will place the element on the bottom right corner of the webpage. 
#### Absolute Positioning
* Element is removed from the normal flow and is considered "out of flow".
* This has no impact on the surrounding element. Using absolute positioning might cause the element to overlap other elements in the webpage.
* We can use top, bottom, left or right to offset the element from its relatively positioned container.
`position: absolute;` is used to position an element absolutely. The element will be positioned with respect to the viewport (visible part of the page) initially but it can be changed. 
If the parent element is set to relative, the child element can be set to absolute and it will be positioned with respect to its parent element.
```HTML
<html>
	<head>
		<style>
			div.relative {
				position: relative;
				width: 400px;
				height: 200px;
				border: 3px solid black;
			}
			div.absolute {
				position: absolute;
				top: 80px;
				right: 0;
				width: 200px;
				height: 100px;
				border: 3px solid black;
			}
		</style>
	</head>
	<body>
		<div class = "relative">
			<p>This div element has position:relative;</p>
			<div class = "absolute">
				<p>This div element has position;absolute;</p>
			</div>
		</div>
	</body>
</html>
```
![[Absolute positioning.png | center]]
>[!note]
>1. The first parent element for which the position is set to relative, the absolutely positioned element will be placed with respect to that.
>2. We use absolutely positioning for single elements like button not for complex elements.
#### Sticky Positioning
An element with `position: sticky;` is placed according to the user's scroll position. A sticky element toggles between relative and fixed depending on the scroll position. It is positioned relative until a given offset position is met in the viewport then is sticks in place (like `position: fixed;`).
>**Note:** 
>1. For sticky positioning to work, you must specify at least one of top, bottom, left or right properties.
>2. Some browsers do not support sticky positioning such as Internet Explorer.
>3. In SAFARI, we have to specify `position: -webkit-sticky;` for sticky positioning to work.

```CSS
div.sticky: {
	position: -webkit-sticky; /* For SAFARI */
	position: sticky;
	top: 0;
}
```
**Code Explanation:** When the user will reach the scroll position of the `div.sticky` element, the element will stick to `top: 0;`.
>[!Note]
>We can also use negative value while positioning an element.
>**For example:** 
>```CSS
>top: -10px;
>right: -25px;
>```
>![[Absolute positioning-negative offset.png | center | 450]]

>[!tip]
>To position a text over an image:
>1. Make a container containing the image and the text. 
>2. Set the container's position to relative.
>3. Decrease the opacity of the image by using `opacity` property in CSS.
>4. Set the position of the text to absolute and give the offsets as needed.

# Developer Skills
**Websites for reference:**
1. [CSS Tricks](https://css-tricks.com/)
2. [MDN Documentation (Unofficial)](https://developer.mozilla.org/en-US/)
3. [Stack Overflow](https://stackoverflow.com/questions)
# Debugging CSS Files
1. Most common bugs in CSS are conflict between the selectors. Avoid writing more complex selectors and try to keep the specificity of the selectors minimum. 
>[!tip]
>Select the selector in VS code and it will highlight the specificity of that particular selector.

2. Another common bug is misspelling the properties. To fix it, inspect the document using the Dev-tools. There the rule that doesn't apply will be crossed off.
3. If no CSS rule is applied, check whether the CSS file is correctly linked with the HTML document.
4. While asking for help on Stack Overflow, paste the code in Code-pen using this [link](https://codepen.io/pen/). And then paste the link to this doc on the web forums to make it easier for people to reference it.
5. To compare two text files visit [Diffchecker](https://www.diffchecker.com/)
> [!tip]
> **Responsive web design**
> Include the following syntax in the `<head>` tag of HTML doc.
> ```
> <meta name="viewport" content="width=device-width, initial-scale=1.0" />
> ```
> For a more responsive design use the `vw` or `vh` units which stands for viewport width and viewport height.
# [[CSS Layouts]]: Floats, Flexbox, and CSS Grid Fundamentals
**What does layout mean?**
- Layout is the way text, images and other content is placed and arranged on a webpage.
- Layout gives the page a visual structure, into which we place our content.
- **Building a layout:** arranging page elements into a visual structure, instead of simply having them placed one after another (normal flow).
## Page Layout vs Component Layout
They are the essential concepts for structuring and designing web pages.
### Page Layouts
They refer to the overall structure and arrangement of major sections of web page. Common elements of the page layout include:
- **Header:** Typically located at the top, containing the title of the page and the logo.
- **Navigation Bar:** A set of links that allow the user to navigate through the website.
- **Main Content Area:** The primary section where main content is displayed.
- **Sidebar:** An optional area that can contain additional links, advertisements or other contents.
- **Footer:** Usually found at the bottom of the page, containing copyright information, contact links or additional navigation.
#### Types of Page Layouts
1. **Fixed Layout:** Uses fixed pixel values for widths and heights, resulting in a layout that does not change with the browser size.
2. **Fluid Layout:** Utilizes percentages for widths, allowing the layout to adapt to the size of the browser window.
3. **Responsive Layout:** Combines fluid layout with media queries to ensure that the design adjusts to different screen sizes and orientations, providing an optimal viewing experience across devices.
4. **Grid Layout:** A 2-dimensional layout system that allows for complex arrangements of elements in rows and columns, making it easer to design intricate layouts without relying on floats.
### Component Layouts
- They focus on arrangement of smaller elements within a page, such as buttons, cards and [[Forms]].
- These layouts are often used within the main content area and can be structures using various CSS techniques.
#### Component Layout Techniques
1. **Flexbox:** 
- A 1-dimensional layout model that allows for easy alignment and distribution of space among items in a container.
- It is particularly useful for building navigation menus and card layouts.
2. **CSS Grid:**
- A 2-dimensional layout system that provides more control over the placement of elements.
- It is suitable for magazine-style layouts or image galleries.
3. **Media Queries:** 
- Used to apply different styles based on the device's characteristics, such as screen size and orientation.
- this technique is crucial for creating responsive component layout that adapt to various devices.
## The 3 ways of Building Layouts with CSS
### Float Layouts
The old way of building layouts of all sizes, using the `float` CSS property.
Still used but getting outdated fast.
- Using floats takes the element out of the normal flow and makes other elements float around it.
![[float layout.png | center | 250]]
Sometimes, using `float` property causes a phenomenon called Collapsing elements.
Collapsing elements generally refers to scenarios where an element's height or dimensions become zero due to specific conditions, often leading to unexpected layout behavior. 
This can occur in several contexts.
1. **Margin collapse:**
- This occurs when the vertical margins of adjacent block-level elements combine, rather than stacking.
- **For example,** if an element has a `margin-top` and the element above has `margin-bottom`, the resulting space between them is the greater of the two margins, not the sum.
- This can lead to situations where the space between elements appears smaller than intended, effectively collapsing the margins.
![[margin collapse.png | center | 400]]
2. **Empty element collapse:**
- An empty block-level element, such as a `<div>` with no content, will collapse to a height of zero.
- This can be resolved by adding content, setting a minimum height by using CSS property like `min-height`.
3. **Floating element collapse:**
- When a parent element contains only floated children, it may collapse because it does not recognize the height of the floated children.
- This can be fixed by applying a `clearfix` method or setting the `overflow` property of the parent to `auto` or `hidden`, which establishes a new block formatting context.
4. **Absolute positioning collapse:**
- If a parent container holds absolutely positioned elements without an explicit height or width, it may collapse.
- To prevent this, the parent should have a defined height or width.
#### Absolute Positioning vs Floats

| **Normal Flow**                                                         | **Absolute Positioning**                                                                          | **Floats**                                                       |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Default positioning.                                                    | Element is removed from the **normal flow**: out of flow.                                         | Element is removed from the **normal flow**: out of flow.        |
| Element is in flow.                                                     | No impact on surrounding elements, might overlap them.                                            | Texts and inline elements will wrap around the floated elements. |
| Elements are simply laid out according to their order in the HTML code. | We use top, bottom, left or right to offset the element from its relatively positioned container. | The container will not adjust its height to the element.         |
| **Default Positioning:** `position: relative`                           | `position: absolute`                                                                              | `float: left` or `float: right`                                  |
#### Clearing Floats
- To clear the floats on the web page, we use `clear` property.
- The `clear` property in CSS is used to control the behavior of an element in relation to floated elements that precede it.
- It determines whether an element should be moved below the floating elements, thereby preventing from wrapping around it.

**Syntax:**
The `clear` property can take the following values:
- `none`: This is the default value. It allows the element to be positioned next to the floated elements without any restrictions.
- `left`: The element will be moved below any floated elements on the left side.
- `right`: The element will be moved below any floated elements on the right side.
- `both`: The element will be moved below all the floated elements, regardless of whether they are on the left or right.
- `inline-start`: Moves the element down to clear floats on the start side of its containing block (left for left-to-right languages).
- `inline-end`: Moves the element down to clear floats on the end side of its containing block (right for left-to-right languages).

**Functionality:**
- When an element is floated using `float` property, subsequent elements may wrap around it.
- The `clear` property is applied to prevent this wrapping and to ensure that the cleared element appears below the floated elements.
- This is particularly useful in layouts where you want to maintain a specific order or alignment of elements.

**For example:**
```CSS
img {
	float: left;
}

p {
	clear: left; /* This will push the paragraph below the floated image */
}
```
#### Fixing the collapsed elements due to `float` property
Using floats may cause the parent element to collapse and hence creating undesired results. To fix the issue, we use the `clearfix` hack.
Consider the following example:
```HTML
<header class="clearfix">
	<h1></h1>
	<nav></nav>
</header>
```

```CSS
h1 {
	float: left;
}
nav {
	float: right;
}

/* After applying the above properties, the header element will colapse. */
/* To fix it: */

.clearfix::after {    /* After pseudo-element will create a custom element that will be the very last child of the current element */
	clear: both;
	/* The last child will only appear if it has a content in it, even if it's just an empty string */
	content: "";
	/* Since the new element will be an inline element and clear properety only works with block-levell elements, we need to change it to block-level element */
	display: block;
}
```
### Flexbox
One of the modern ways of laying out elements in a 1-dimensional row without using floats.
Perfect for simpler component layouts.
![[flexbox layout_overview.png | center | 250]]
To use the flexbox, use `display` property set to `flex` on any container element that contains child elements. After the `display` property set to `flex`, all child elements will be arranged side by side.
The child elements within the flex container are known as flex items.
**For instance:** `display: flex;`

**Some important notes:**
- After the container is set to flex, the flex items will take exactly the space needed to fit the contents within them, unless specified.
- If no height is specified, the flex-items will take up exactly the space required to fit-the content.
- If the height for any of the flex item is specified, then the largest height will be applied to each flex items, unless explicitly specified for each item.
#### Flexbox Overview
**What is flexbox?**
- It is a set of related CSS properties for building **1-dimensional** layouts.
- The main idea behind flexbox is that empty space inside a container element can be automatically divided by its child elements.
- Flexbox makes it easy to automatically align items to one another inside a parent container, both horizontally and vertically.
- Flexbox solves common problems such as vertical centering and creating equal height columns.
- Flexbox is perfect for replacing floats, allowing us to write fewer and cleaner HTML and CSS code.

**Flexbox Terminology**
- The element on which we want to use flexbox is called flex container.
- In order to create a flex container, we have to set the `display` property of the container to `flex`.
- After setting the creating a flexbox, all the direct children of that container will become flex items.
- The direction in which these flex items are laid out is called the main-axis.
- The perpendicular axis is called the cross-axis.
- We can change the direction of main and cross axes. We can also align items along both the axes.
![[flexbox terminologies.png | center | 600]]
**Setting the `flex-direction` to column:**
![[flexDirectionColumn.png | center]]
#### Flexbox properties
- `align-items`: defines the values to align flex-items along the cross-axis (vertically, by default. It takes values like `center`, `flex-start`, `flex-end`. By default the value is set to `stretch`, which takes up the entire vertical space of the container.
- `justify-content`: defines the values to align flex-items along the main axis (horizontally, by default) within the container. It takes following values:
	- `center`: centers the content horizontally within the container.
	- `space-between`: remaining horizontal space will be evenly distributed among the flex-items.
	- `space-around`: flex items are evenly distributed on the horizontal line with half sized spaces on the either end.
![[flexbox properties cheatsheet.png | center]]
#### Spacing and aligning flex items
- Using `align-items` will make it so that all the flex items will have the same alignment.
- To override that for any particular flex item, we can use the `align-self` property for that item. It can take all the values that `align-items` would take.
- Changing the order of flex items can be very helpful when we are adapting to a mobile screen.
- The `order` property changes the order of the items without changing the actual position of the items in the source code.
- By default, order of all elements in the flex container are set to 0.
- To move the element to the front, the number assigned to the item must be smaller than all the order assigned to all the other items.
- Similarly, to move the element to the very last of the container, the number assigned to its order must be the largest of all the numbers assigned to the order of other elements.
**For example:**
![[order-of-elements-flexbox.png | center]]

**Creating space manually between the flex items:**
There are currently 2 ways to add space manually between the flex items:
- Using margins. 
- Using `gap` property.

The `gap` property successfully adds gap between the space manually without adding any additional margins to the item.
#### The `flex` property
This property is actually used to size the flex items.
It is as shorthand property for `flex-grow`, `flex-shrink` and `flex-basis`.
`flex-basis`: 
- When we want to change the width of the flex items, we don't use width property. We use `flex-basis`.  **For example:** `flex-basis: 100px;`
* The elements will still take up enough space to fit the content, but the minimum-width will be set by this property. The browser treats this property as a recommendation.
* If the `flex-basis` defines the width of the elements to be a bit larger so that it doesn't fit inside the parent container, by default, the elements will be shrunk to fit the container. 

`flex-shrink`:
* This is because, `flex-shrink` is set to 1 by default.
* To change that, we can use `flex-shrink: 0;`. This will not automatically shrink the flex items automatically. But the elements may overflow the container, if the container is not big enough.

`flex-grow`:
* The `flex-grow` property defines whether the elements are allowed to grow as big as they can or not.
* By default it is set to 0.
* If it is set to 1, the remaining space within the parent container will be divided equally among the flex-items whose `flex-grow` property is set to 1 to fill up the whole container.
* If it is set to a bigger number than other flex items within that container, the item with the bigger number will get that much bigger space of the remaining empty space. 

`flex`: 
- Since it is a shorthand for the `flex-grow`, `flex-shrink` and `flex-basis`, it can be used to define all the three properties at once. 
- The default version is `flex: 0 1 auto;`, meaning `flex-grow:0`, `flex-shrink:1` and `flex-basis:auto`.
- Using just `flex: 1;` will set the `flex-grow` to 1.
### CSS Grid
For laying out elements in a fully fledged 2-dimensional grid. 
Perfect for page layouts and complex components.
![[css_grid_overview.png | center | 250]]
`display: grid;`
Just like in flexbox we have flex container and flex items, in grids we have grid container and grid items.
#### Key Features of CSS Grid
- **Grid Container:** It is the parent element that contains the grid items. It is defined by `display: grid;` or `display: inline-grid;`.
- **Grid Items:** They are the child elements of the grid container. They are automatically placed into the grid cells.
- **Grid Lines:** The horizontal or vertical lines that make up the structure of the grid. They are used to position and size the grid items.
- **Grid Tracks:** The space between two adjacent grid lines. They define the rows and columns of the grid.
- **Grid Cells:** The space between four adjacent grid lines. It is the smallest unit of the grid.
- **Grid Areas:** A rectangular area on the grid, defined by four grid lines. It can span multiple cells.
#### Advantages of Using CSS Grid
- **Easier layout creation:** Grids make it easier to create complex layouts compared to floats and positioning methods.
- **Responsive design:** Grid layouts can easily adapt to different screen sizes.
- **Separation of structure and layout:** The HTL layout is structure is independent of the CSS layout, making it more maintainable. 
- **Overlap and Layering:** Grid elements can overlap and be layered, similar to CSS positioned elements.
- **Alignment control:** Grids provide advanced control over the alignment of grid items along both the x and y axes.
#### Defining the structure of the grid layout
Use the `display: grid;` property to change the layout to grid layout.

`grid-template-columns`: 
- It is essential for defining the structure of a grid layout by specifying the number and size of the columns.
- It allows for creation of flexible and responsive layouts by controlling how space is distributed among the columns of the grid container.
- **Syntax:** `grid-template-columns: <track-list>;`
- **Track List Values:**
	- **Fixed lengths:** For e.g., 100px, 50%. Specifies an exact size for the columns.
	- **Flexible lengths:** For e.g., `fr` units. Distributes available space proportionally. For e.g., `1fr` means one fraction of the available space.
	- **Keywords:** Such as `auto`, `min-content`, and `max-content` adjusts the column size based on the content size.
- **Property Values:**
	- `none`: No explicit columns are defined. Columns are created as needed based on the content.
	- `auto`: The size of the columns is determined by the size of the content. The column will occupy exactly the space it needs in order to fit the content within it. Often times we need at least on column to utilize this property in the grid layout.
	- `max-content`: Sets the column size based on the largest item in that column.
	- `min-content`: Sets the column size based on the smallest item in that column.
	- `length`: Specifies the size using units like pixels, or percentages.
	- `initial`: Resets the property to its default value.
	- `inherit`: Inherits the property value from its parent element.

> [!Default behavior]
> If any child element within the grid has an explicitly defined height, the height for all the items within that row, will be the same as that.

To override this behavior, we use:
`grid-template-rows`:
- It is used to define the size and number of rows in the grid container.
- **Syntax:** `grid-template-rows: none | <track-list> | <auto-track-list> | subgrid;`

**Values:**
- `none`
	- This is the default value, meaning no rows explicit rows are defined.
	- Rows are created implicitly based on the content size.
- `<track-list>` It is a space-separated list of values that specify the height of each row. This can include:
	- **Fixed Lengths:** For e.g., 100px, 50%. Sets a specific height for the row.
	- **Flexible units:** For example, `fr`. Distributes available space among rows. `1fr` means 1 fraction of the available height.
	- **Keywords:** Such as `auto`, `min-content`, `max-content`. Adjusts the row size based on the content size.
- `<auto-track-list>`: Similar to `<track-list>` but allows for automatic generation of rows based on the content.
- `subgrid`: This value allows a nested grid to inherit the row definitions from its parent grid.

> The `grid-template-rows` can be combined with the `grid-template-columns` to create a complete grid layout.
> The property can also utilize the `fit-content()` function to set row heights based on the content size, ensuring that rows adjust dynamically.

`gap`: It is the only way to define space between the grid elements. Do not use margins. It is also defined as `grid-gap`. 

`column-gap`: Sets the size of the gap between the element's columns. The property can take following values:
- `normal`: The browser's default(initial) spacing is used between the columns. For multi-column layouts this is specified as `1em`. For all other layout types it is 0.
- `<lenght>`: The size of the gap between columns, defined as a `<lenght>`. The value must be non-negative.
- `<percentage>`: The size of the gap between the columns defined as a percentage. This also must be non-negative.

`row-gap`: This property sets the size of the gap between an element's rows. This takes all the values that `column-gap` takes.
#### What is a CSS Grid?
- A set of CSS properties for building 2-dimensional layouts.
- The main idea behind the CSS Grid is that we divide a container element into rows and columns that can be filled with its child elements.
- In two-dimensional contexts, CSS grid allows us to write less nested HTML and easier to read CSS files.
- CSS Grid is not meant to replace flexbox! Instead, they work perfectly together. Flexbox is used for 1-D layouts while CSS Grid is used for 2-D layouts.
#### Basic CSS Grid Terminologies
![[Basic CSS Grid Terminologies.png | center | 650]]
> Unlike Flexbox, we can not change the direction of the row and column axes.
#### More CSS Grid Terminologies
**Grid lines:**
- These lines divide the grid into rows and columns.
- They play a crucial role in positioning the grid items within the layout.
- Each grid is defined by vertical and horizontal lines, which can be referred to as column lines and row lines respectively.
- Positive numbers are used to reference lines from the start of the grid. **For example,** in a grid of three columns, the column lines would be numbered as 1, ,2 ,3 and 4 (with 4 being the last line of that column).
- Negative numbers can also be used to reference the lines. -1 refers to the last line, -2 refers to the second last and so on. 
- This is particularly useful for responsive designs, allowing items to adapt to changes in the grid structure without needing to recalculate line numbers.
- Grid lines can also be explicitly named using the square brackets in `grid-template-columns` and `grid-template-rows` properties.
- This allows for a more readable and maintainable code, as you can refer to the lines using names instead of the numbers.

For example;
```CSS
.grid-container {
	dispplay: grid;
	grid-template-columns: [start] 100px [middle] 1fr [end];
	grid-template-rows: [top] 50px [bottom];
}
```
![[naming-grid-lines.png | center | 500]]
- Grid lines are also essential for positioning grid items.
- You can specify where an item should start and end using `grid-columnn-start`, `grid-coolumn-end`, `grid-row-start` and `grid-row-end`.

For example;
```CSS
.item {
	grid-column: 1 / 3; /* Starts at column line 1 and ends at column lne 3 */
	grid-row: 1 / 2; /* Starts at row line 1 and ends at row line 2 */
}
```
>[!Note]
>If the second (end) value is 1 greater than the first (start) value, then we can just omit the second value.
>**For example:**
>`grid-column: 1 / 2;` is same as `grid-column: 1;`.

**Spanning the grid items across multiple cells:**
Consider the following example:
```CSS
.grid-item {
	grid-column: 1 / 4; /* This item will span across 3 cells */
}
```
There is another way of achieving this result if we do not want to calculate the last grid line.
**For example:**
```CSS
.grid-item {
	grid-column: 1 / span 3; /* This element will also span 3 cells */
}
```
To span the element to the last column, we can use following property instead of manually calculating the columns or cells to span.
```CSS
.grid-item {
	grid-column: 1 / -1; /* This element will span the whole column. */
}
```
****
**Grid cells:**
- In CSS Grid layout, a grid cell is the smallest unit of the grid.
- It is defined as the space between the four intersecting grid line.
- Specifically, it is bordered by 2 adjacent row grid lines and 2 adjacent column grid lines.
- Each individual cell can be occupied by a grid item.
- If grid items are not explicitly placed using the grid properties, they will be automatically be placed within the next available cell according to the auto-placement algorithm.
- The algorithm fills cells row by row from left to right, creating new rows if necessary.

**Grid area:**
- A grid area can consist of one or more cells.
- For instance, a grid item can span multiple cells, creating a larger rectangular area on the grid.

**Gutters (Gaps):**
- They refer to the spaces between rows and columns in CSS grid and flexbox layouts.
- They help create visual separation between grid items.

**Grid Tracks:**
- They are the rows and columns that make up a CSS grid layout.
- They are defined by the grid lines that divide the grid container into individual cells.
![[more-css-grid-terminologies.png | center | 650]]
#### CSS Grid Properties - Overview
![[css-grid-property-overview.png | center]]
#### Sizing Grid Columns and Rows
**Using `fr` units in columns:**
- Using `px` units are absolute and can not be change dynamically.
- `fr` units are used for a responsive design.
- `1fr` refers to 1 fraction of the remaining space.

Consider the following example:
```css
.grid-container {
	display: grid;
	grid-template-columns: 2fr 1fr 1fr 1fr;
}
```
In the above example, the grid container will be divided into 5 parts (2 + 1 + 1 + 1), out of which 2-fraction of the space will be given to the first column and 1-fraction of the space will be allocated to the remaining 3 columns.

**Using repeat function:**
- It is used within the grid layout s to simplify the definition of multiple rows or columns that share the same size.
- The `repeat()` function takes two main arguments:
	- **Number of repetitions:** This specifies how many times to repeat the track list. It can be an integer or the keywords `auto-fill` or `auto-fit`.
	- **Track List:** This defines the size of each track. It can include fixed sizes, fractional units or other CSS length units.
- `auto-fill`: Fills the rows with as many columns as will fit, creating empty space if there is extra space.
- `auto-fit`: Similar to `auto-fill` but it collapses empty tracks, allowing the items to stretch and fill the available space.

Consider the following example:
```css
.grid-container {
	display: grid;
	grid-template-columns: 1fr 1fr 1fr 1fr;
}
```
The above example will divide the grid space into 4 equal width columns. However, there is another way to write this property.
```CSS
.grid-container {
	display: grid;
	grid-template-columns: repeat(4, 1fr);
	/* This will repeat the size 1fr 4 times. */
}
```
>[!Note]
>**Explicit rows:** Rows that are defined with explicit height in the grid layout are explicit rows.
>**Implicit rows:** Rows that are added automatically when we run out of space in the grid container are called implicit rows.

**Using `fr` units in rows:**
- The default behavior for the height of the rows is defined by the largest height of the grid items, unless height of the grid-container is explicitly defined.
- `auto` keyword can also be used to size the grid rows which makes it so that the row only takes as much space as it needs to fill the content within it.

#### Aligning Grid Items and Tracks
**Aligning tracks inside of the container:** We can use `justify-content` and `align-content` to align the tracks inside of the grid container. They are pretty similar to the properties used to align the flex items and they also take all the arguments that these properties take in flex items.
It will be helpful to align the tracks when the grid container is bigger than the content within it.

**Aligning items within the grid cells:** To align items within the cells, we can use `align-ites` and `justify-items` properties.
#### Building a simple CSS Grid Layout
- Flexbox and CSS Grid work well together. 
- Flexbox is used for 1-d layouts whereas CSS grid is used fore 2-d layouts.
- Small layouts like component layouts can be styled using the flexbox.
- Page layouts can be styled easily using the grid layout.
# Shadows in CSS
To apply shadow to any element, use `box-shadow` property of CSS.
- It can be applied to any block-level element, such as `<div>`, `<p>`, or `<img>`.
- The basic syntax of the `box-shadow` property is:
```CSS
box-shadow: h-offset v-offset blur-radius spread-radius color | inset;
```
**Parameters:**
- `h-offset`: Required. The horizontal offset of the shadow. A positive value moves the shadow to the right, while a negative shadow moves it to the left.
- `v-offset`: Required. The vertical offset of the shadow. A positive value moves the shadow down, while a negative value moves it up.
- `blur-radius`: Optional. It determines how blurred the shadow is. A higher value results in a more blurred shadow.
- `spread-radius`: Optional. It affects the size of the shadow. A positive value increases the size of the shadow while a negative value decreases it.
- `color`: Optional. The color of the shadow. If omitted, the shadow defaults to the current text color. 
- `inset`: Optional. If specified, the shadow is drawn inside of the element instead of the outside, creating an inner shadow effect.

**For example;**
```CSS
box-shadow: 10px 10px 5px 0px rgba(0, 0, 0, 0.5);
```
## Multiple Shadows
In CSS, you can also apply multiple shadows to the same element by separating each shadow definition with a comma.
**For example;**
```CSS
box-shadow: 5px 5px 5px rgba(0, 0, 0, 0.5), -5px -5px 5px rgba(255, 0, 0, 0.5);
```
## Text Shadows
- The `text-shadow` property in CSS is used to apply shadows to the text.
- It allows developers to create various text effects, from subtle shadows to dramatic glowing text.

**Syntax:**
```CSS
text-shadow: h-shadow v-shadow blur-radius color | none | initial | inherit;
```
**Parameters:**
- `h-shadow`: Required. Specifies the horizontal shadow position. Positive values move the shadow to the right, while negative values move it to the left.
- `v-shadow`: Required. Specifies the vertical shadow position. Positive values move the shadow down, while negative values move it up.
- `blur-radius`: Optional. Sets the blur radius of the shadow. The default value is 0, meaning the shadow will be sharp and not blurred.
- `color`: Optional. Defines the color of the shadow. If omitted, it defaults to the text color. Colors can be specified using various formats, including hex, RGB, RGBA, and named colors.
- `none`: Represents no shadow. This is the default value.
- `initial`: Resets the property to its default value.
- `inherit`: Inherits the property from its parent element.

>We can also apply multiple shadows to the text by separating each shadow definition by a comma.

# Vertical Centering with Absolute Position and Transform
![[verticalCentering.png | center]]
# Transform Property in CSS
- It allows you to apply various transformations on the HTML elements, such as rotating, scaling, skewing, and translating(moving) them.
- It modifies the visual appearance and position of elements without affecting the normal document flow.

**Syntax:**
```CSS
selector {
	transform: function(parameters);
}
```
## Common Transformation Functions
`translate()`: Moves an element from its current position.
- `translate(x, y)`: Moves the element along X and Y axes.
- `translate(x)`: Moves the element along X-axis.
- `translate(y)`: Moves the element along Y-axis.

`rotate()`: Rotates an element around a specified point.
- `rotate(angle)`: Rotates the element by the specified angle(in degrees or radians).
- `rotateX(angle)`, `rotateY(angle)`, `rotateZ(angle)`: Rotates the element around the respective axes.

`scale()`: Resizes an element.
- `scale(x, y)`: Scales the element in the X and Y directions.
- `scaleX(x)`, `scaleY(y)`: Scales the element along the respective axes.

`skew()`: Skews an element along X and Y axes.
- `skew(x-angle, y-angle)`: Skews the element by the specified angles.

`matrix()`: Applies a 2d transformation using a transform matrix.
- `matrix(a, b, c, d, e, f)`: Defines a transformation in terms of a matrix.

**For example;**
```CSS
.box { 
	transform: translate(50px, 100px) rotate(45deg) scale(1.5); 
}
```
**Explanation:** In this example, the element with the class `.box` is moved 50 pixels to the right and 100 pixels down, rotated 45 degrees, and scaled to 150% of its original size.
> In case multiple transformations are applied in a single line(as done in the above example), the order of transformation will matter. The transformations will be applied from left to right.

# Background-Image Property
- `background-image` property is used to set one or more background images for an element.
- These images can be specified using URLs, gradients, etc.

**Syntax:**
```CSS
background-image: url('image_url') | none | initial | inherit;
```
- **`url('image_url')`**: Specifies the URL of the image. Multiple URLs can be separated by commas to set multiple background images.
- **`none`**: The default value, which means no image will be displayed.
- **`initial`**: Sets the property to its default value.
- **`inherit`**: Inherits the property value from the parent element.

**Usage:**
- It can be used with other background properties like `background-repeat`, `background-position`, and `background-size` to control the image's behavior.
- If an image can't be loaded, `background-color` property can be used as a fallback.
- When multiple images are specified within the URL, the first image is displayed on top, and subsequent images are drawn underneath.

**Using gradient as background image:**
```CSS
body { 
	background-image: linear-gradient(to right, #ff7e5f, #feb47b); 
}
```
# Background-Size Property
- It is used to specify the size of the background images for elements.

**Syntax:**
```CSS
background-size: auto | length | percentage | cover | contain | initial;
```
1. **`auto`**: This is the default value. The background image is displayed in its original size.
2. **`length`**: You can specify the size using length units (e.g., pixels, ems). For example, `background-size: 300px 200px;` sets the width to 300 pixels and the height to 200 pixels. If only one value is provided, the second value defaults to `auto`.
3. **`percentage`**: This allows you to set the size relative to the container's dimensions. For example, `background-size: 50% 100%;` will make the background image 50% of the container's width and 100% of its height.
4. **`cover`**: This value scales the background image to cover the entire container while maintaining its aspect ratio. The image may be cropped if the aspect ratio of the image does not match that of the container.
5. **`contain`**: This value scales the background image to fit within the container without cropping. The entire image will be visible, but there may be empty space if the aspect ratios differ.
6. **`initial`**: Sets the property to its default value, which is `auto`.
7. **`inherit`**: Inherits the property value from its parent element.

**Using percentages:**
```CSS
.responsive { 
background-image: url("responsive.jpg"); background-size: 100% 50%; 
/* 100% width, 50% height */ 
}
```
# Overflow Property
- It controls how the content that exceeds the dimension of its container is handled.
- It determines whether to clip the contents, add scrollbars, or allow content to overflow outside of the element's box.

**Syntax:**
```CSS
overflow: visible | hidden | scroll | auto | initial | inherit;
```
1. **`visible`**: This is the default value. The content is not clipped and can overflow outside the element's box. There are no scrollbars, and the overflowed content remains visible.
2. **`hidden`**: The overflowed content is clipped, and the rest of the content is not visible. This setting does not provide any scrollbars, meaning users cannot access the hidden content.
3. **`scroll`**: The overflowed content is clipped, but scrollbars are added to allow users to scroll through the hidden content. Scrollbars will appear regardless of whether the content overflows or not.
4. **`auto`**: This value behaves like `scroll`, but scrollbars are added only when necessary. If the content fits within the container, no scrollbars will be shown.
5. **`initial`**: Sets the property to its default value, which is `visible`.
6. **`inherit`**: The property value is inherited from its parent element.

**Usage:**
- It is particularly useful for bloc-level elements with a specified height or width.
-  It is important to note that the property only works when the element has a defined size, otherwise, the content will simply expand the element to fit.

**Related properties:**
- `overflow-x`: Controls the horizontal overflow behavior (left/right).
- `overflow-y`: Controls the vertical overflow behavior (top/bottom).
# Transition Property
- This property allows for smooth animations when changing the state of an element.
- It specifies which CSS properties will undergo a transition effect, enabling gradual changes rather than abrupt shifts.
- It determines the specific CSS properties that will be animated when their value changes.
- It is a shorthand property that allows you to specify the transition effects for multiple CSS properties.
- It combines the properties to be transitioned, the duration of the transition, the timing function, and any delay before the transition starts into a single declaration.
- The syntax of the `transition` is as follows:
```CSS
transition: <property> <duration> <timing-function> <delay>;
```
**Parameters:**
- `<property>`: CSS property or properties to which the transition effect will be applied. Multiple properties can be specified by separating them with commas.
- `<duration>`: The time it takes for the transition to complete.
- `<timing-function>`: Defines the speed curve of the transition, for example, `ease`, `linear`, `ease-in-out`.
- `<delay>`: The time to wait before starting the transition.

>- If any part of the shorthand is omitted, then it defaults to pre-defined values. 
>- Always ensure that at least one property has a non-zero duration, otherwise the transitions will not be visible.

