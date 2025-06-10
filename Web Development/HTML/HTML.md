**Extension:** demo.html

**Types of webpage:**
There are two categories of webpages. Static and Dynamic webpages. They refer to the ways in which websites deliver and display content.
>*Some websites also often term themselves as hybrid, meaning they are made up of both static and dynamic webpages.*
---
### Static Websites: 
When the files from the server are sent to the browser as they are (without any transformation), then that is a static website.
### Dynamic websites:
When the website is dynamically assembled in the background from different pieces on the server, then that is a dynamic website. 
**Note:** Dynamic [[Web Hosting]] is ideal for websites that have complex and interactive content, such as e-commerce, social media, or online applications.

>[!info]
>**HTML:** responsible for contents to be displayed (*nouns*)
>**[[CSS]]:** responsible for presentation of the content, their styling, etc. (*adjectives*)
>**JS:** programming language of the front-end, adds dynamic and interactive effects. (*verbs*)
>>can be used to manipulate the content or [[CSS]]
>>can be used to load data from the web servers
>>to build entire front-end applications (web-apps)
>>---

The key difference between static and dynamic websites is that static websites have stable content where every user sees the exact same thing on each individual page, e.g., privacy policy page, whereas dynamic websites allow the content to change with the user.

## Creating a webpage

**Basic HTML tags**
1. Head tag
```html
<head>  ---->opening tag
	<title>Webpage title</title>
</head> ---->closing tag
```

2. Body tag: This is the body of the webpage
```HTML
<body>----</body>
```

3. Heading1, Heading2,.....,Heading6
```HTML
<h1>-----</h1>
<h2>-----</h2>
.
.
.
<h6>-----</h6>
```

4. Paragraphs
```HTML
<p>-----</p>
```

>[!info]
>**Empty Tags:**
>The tags that don't contain any closing tags are called empty tags. Even though they don't contain any closing tag, the perform some action in the webpage.
>Examples of some empty tags include:
>1. `<br>`: inserts a line break in the webpage.
>2. `<hr>`: inserts a horizontal line in the webpage.
>3. `<img>`: displays the image on the webpage that were given the `src` attribute.
>4. `<input>`: used in [[Forms]] to take input from the user. We can define the type of the input that is to be taken.
>5. `<link>`: used to link the HTML document 
### HTML: Hyper Text Markup Language
* used to structure and describe the content of the webpage
* consists of elements that describe various types of contents, such as paragraphs, links, headings, images, videos, etc.
* browsers understand HTML and render HTML code as websites

```HTML
<p>  --->opening tag
	HTML is a markup language. --->content
</p>  --->closing tag
```

>The above block of code demonstrates a paragraph element in HTML
---
1. **Opening tag:** Name of the element wrapped in '<' and '>'.
2. **Content:** content of the element. Within an element there might be another element which is also known as a child element. The element containing the child element is called a parent element.
>Some elements do not have a content associated with them. They may only have an opening tag for e.g., `<img>` .
---
1. **Closing tag:** Same as opening tag but with a forward slash (/). When an element has no content it is omitted.

### HTML document structure
```HTML
<!DOCTYPE html>
	<html>
		<head> </head>
		<body> </body>
	</html>
```
> The spaces/indentation at the beginning of each line is optional. It doesn't affect the page but improves the code readability.
---

**Head Element:** Contains information that is not visible on the browser window. This may include title of the page, additional info about the page, link to [[CSS]] files, etc.

**Body element:** This contains elements that are to be visible on the browser window.

### Text and other Elements
1. **Headings:**
There are 6 different headings available.
```HTML
<h1> --- </h1>
<h2> --- </h2>
.
.
.
<h6> --- </h6>
```

2. **Comments in HTML:**
```HTML
<!---your code--->
```

3. **Bold element:**
```HTML
<b>----</b>
```

But in this method, 'b' doesn't have a semantic meaning.
For semantic HTML;
```HTML
<strong> --- </strong>  
```

In this case the content inside "strong" element has a more sematic meaning attached to it.

4. **Italic Element:**
```HTML
<i> --- </i>
```

Again, 'i' doesn't have a semantic meaning. For a more semantic HTML;
```HTML
<em> --- </em>
```

5. **Button Element:**
Button element is used to create a clickable button on the page.
`<button></button>`
To use the button to redirect the user to a different page, use the button inside [[Forms]] setting the action attribute the the page you want the user to be redirected to.
**For Example:**
```HTML
<form action="#">
	<button></button>
</form>
```
## Lists in HTML
### Ordered lists
```HTML
<ol> 
	<li> --- </li>
	<li> --- </li>
</ol>
```

* "li" is the element for representing list items.
* list items are child element of the ordered list.
* Ordered list id the parent element of the list items.

### Unordered lists
```HTML
<ul> 
	<li> --- </li>
	<li> --- </li>
</ul>
```

## Images and their Attributes
The image element doesn't have a closing tag. It needs attributes to specify which element to display.
**Attributes:** They are pieces of data that can be used to describe elements. There are a lot of attributes available in HTML. 

Examples of some attributes for images are:
1. `src` attribute: This attribute is used to specify the source of the image. It is assigned the link to the image source.
```HTML
<img src = "image-name.jpg"/>
```
2. `alt` attribute: Another attribute for <img> `<img>` is alt (alternative text). They describe what the image is about. It helps in better SEO([[Search Engine Optimization]])
```HTML
<img src = "imageName.jpg" alt = "specification"/>
```
>If the image can't be found the alt text will appear on the screen.
***
1. `width` attribute: It is used to describe the width of the element.
```HTML
<img 
	src = "imageName.jpg" 
	alt = "specification" 
	width = "500px"
	/>
```
4. `height` attribute: It specifies the height of the element.
```HTML
<img
	 src = "imageName.jpg"
	 alt = "specification"
	 width = "500px"
	 height = "500px"
	 />
```

If image is not available in the same directory as the HTML docs, then the following snippet will be used:
```HTML
<img src = "folderName/imageName.jpg" alt = "imageSpecification"/>
```
>We'll assign the path link of the image to the `src` attribute.
## Specifying the language of the webpage
We specify the language the webpage is supposed to be read in inside the `html` tag. The attribute to specify the language is `lang`. Its value differs depending on various languages. For example, for English language we use `lang = "en"`.
```HTML
<!DOCTYPE html>
<html lang = "en">
	<head></head>
	<body></body>
</html>
```

## Specifying the [[Charset]] used in the document
**Character Set:** It is a mapping of character to their identifying code values. The character-set most commonly used in computers is Unicode.
**Attribute:** `charset` attribute is used to specify the character set of the html document.
The attribute for character set is used inside the meta element.
* `<meta>` tag defines the [[Metadata]] about an HTML document.
* `<meta>` tag always go inside the `<head>` element.
* They are typically used to specify character set, page descriptions, keywords, author of the document and viewport settings.
```HTML
<!DOCTYPE html>
<html lang = "en">
	<head>
		<meta charset = "UTF-8"/>
	</head>
	<body></body>
</html>
```

## Hyperlinks
**Element Used:** `<a></a>` (anchor) element is used to specify links in our webpages.
**Attributes:** `href` attribute is used to specify the link inside the anchor element. `href` is assigned the link to the page where that specific link is expected to be pointing.
* They point to other pages of our own website.
* They may also point to other pages of a different website.
Both conditions require different approaches for embedding the links in the html document.
1. **To point to other websites**
```HTML
<a href = "weblinkToBePastedHere"> Text to be displayed </a>
```
The above snippet will open the pointed webpage inside the current tab.

> If the link needs to open the new webpage on a new tab then it requires another attribute to specify the target for opening the link into a new tab.
---
* `target = "_blank"` is used inside the opening tag of the anchor element to open the link in a new tab.
```HTML
<a href = "linkToBePastedHere" target = "_blank"> Text to be displayed </a>
```

2. **Specifying links to navigate the website internally**
To accomplish this task, we provide the name of the html document the link needs to be pointing to the `href` attribute.
```HTML
<a href = "dummyDoc.html"> Text to be displayed </a>
```

> We can also create dummy links in our webpages that don't point anywhere on the web.
> **Note:** `<a> text to be displayed </a>` will just act like a normal text because every element in HTML behaves like one unless proper attributes are applied to them.
---

To do so, `href` attribute can be assigned "#" as its value. This will create an empty link.
```HTML
<a href = "#"> Text to be displayed here </a>
```

## Structuring the HTML document
**Containers in HTML docs:** They are tags having both opening and closing tags. They enclose elements like texts, images, videos, etc. We create meaningful (semantic) containers in HTML top structure our html doc.
* HTML container tags are also HTML elements.
* They are used to create a section or a block on a webpage.
* They enable us to divide the sections of the webpage into further sub-sections that are visually distinct from each other.
* This allows us to structure the webpage for easier access of the content.

![[HTML containers.png | center]]

Some most common containers in HTML are:
1. Navigation container: This container is created by using navigation tag, `<nav></nav>`. It is mostly used to enclose a set of links to navigate on the website.
> Any element can be put into any container. There are no rules as to how you structure your document. But it is always the best practice to assign a meaningful container and to keep the document clean.
> They also help in grouping different elements so that applying [[CSS]] properties to these elements will be easier.
---
2. Header container: This container is created using the header element, `<header></header>`. We use this element to group together the header elements of the page (elements present at the top op the page).
>Not to be confused with the `<head></head>` tag. The `head` tag contains information about the webpage that is not visible to the user whereas `header` element is used to group certain elements that lie on the header of the webpage. `header` is a container.
---
3. Article container: The `<article></article>` tag specifies independent, self-contained content. 
* An article should make sense on its own.
* It should be possible to distribute it independently from the rest of the site.
* Potential sources of the article element may include: *forum post, blog post or news story, etc.*

4. Aside container: `<aside></aside>` element is used to enclose some additional information such as related posts, etc.

5. `<div>` container: We use `div` element to create a section of a code in our HTML document but unlike `<article>, <header>, <footer> and <nav>` elements, `<div>` element doesn't have a semantic meaning attached to it.
## Semantic HTML
Semantics in HTML means that certain elements have meaning attached to them.
For example; `<b> vs <strong>`
* `<b>` will simply make the text appear bold with no meaning associated to the text.
* `<strong>` will make the text appear bold while making the text have some semantic meaning that will make the text stand out.
**Why use semantic HTML?**
* We use semantic HTML for better [[Search Engine Optimization]].
* It improves the experience of the user who view the website using various screen reader tools.
## [[HTML Symbol Entities]] (Special Characters)
For different entities / special characters, there are different codes available to be used in html documents. Example of some most common codes used are:
* Copyright symbol (©): &copy
* Euro symbol (€): &euro
## Helpful Extensions for HTML in Visual Studio Code
1. Image preview by Kiss Tomas: previews the image element in HTML document
2. Color Highlight by Sergii Naumov: highlights web color in editor
3. Auto rename tag by Jun Han: auto renames paired HTML/XML tags
## HTML Title Attribute
* The title attribute specifies extra information about an element.
* The information is most often shown as a tooltip text when the mouse hovers over the element.
* The `title` attribute can be used on **any** HTML element. 
* It will validate on any HTML element however, it is not necessarily useful.
* Syntax: `<element title = "text">`
## Span element
* The `<span>` element is an inline container used to marks up a part of a text or the document.
* It has no required attributes but `class`, `id` and `style` are common.
* When used with CSS, the `<span>` element can be used to style parts of the element.
For example:
```HTML
<p>My mother has <span style = "color: blue; font-weight: bold;">blue</span> eyes and my father has <span style = "color: darkolivegreen; font-weight: bold;">dark green</span> eyes.</p>
```
## Table element
The `<table>` element is used to represent data in forms of table, that is a 2d table containing rows and columns.
Inside the `<table></table>` element, there can be one or more than one `<tr>`, `<th>` and `<td>` elements. 
* `<tr>` element defines the **table row**.
* `<th>` defines the **table header**.
* `<td>` defines the **table cells** which contain the data inside the cell.
**For example:**
```HTML
<table>
	<tr>
		<th>Month</th>
		<th>Savings</th>
	</tr>
	<tr>
		<td>January</td>
		<td>$100</td>
	</tr>
</table>
```
An HTML table element can also include `<caption>`, `,colgroup>`, `<thread>`, `<tfoot>` and `<tbody>` elements.
> [!Note]
> 1. HTML table element supports [[Global Attributes in HTML]].
> 2. They also support [[Event attributes in HTML]].

## Root Element
The `<html>` tag is the root element of the HTML document as it defines the whole HTML document. It is the container for all other HTML elements except for the `<!DOCTYPE>` tag.
# Debugging HTML Files
Finding and Fixing error in Code
**Most common Bugs in HTML:** Some elements may remain unclosed.
To solve this problem, look into the webpage and decide where the issue is arising. Then look into the source HTML document to fix it.
### HTML Validator tool
https://validator.w3.org/
To validate the HTML doc, the most simple way is to copy and paste the document in the above webpage. It will show the errors in the doc.
### Diff Checker
https://www.diffchecker.com/
Helps in comparing two similar HTML docs in this context. It compares the two documents and shows the difference between the two text files.
# Blockquote Element
- It is used to denote a section of text that is quoted from another source.
- It is typically used for longer quotations, and helps to distinguish the quoted text from the rest of the webpage.

**Syntax:**
```HTML
<blockquote cite="URL_of_Sources">
	<p>Your quoted text.</p>
</blockquote>
```
# Table Element
Although `<table>` is not used in the modern designs that often. They are still useful in case we want to display any form of tabular data.
- It is a structured way to present data in a grid format, consisting of rows and columns.
- `<table>` defines the entire table and acts as a container for all the table elements within it.
- `<tr>` stands for table-row and defines a single row in the table.
- `<td>` stands for table data. It defines a standard cell within the row.
- `<th>` represents a table header cell. They are used for headings and usually bold and centered by default.
- `<caption>` is an optional element that provides a title or description of the table positioned above or below it.
- `<thead>` used to group header rows.
- `<tbody>` contains the main data.
- `<tfoot>` is for the footer rows.
- `<colgroup>` and `<col>` are used to group columns for styling purposes.
## Border-Collapse Property for Table Borders
- `border-collapse` property is used to control the rendering of table borders in HTML tables.
- It determines whether the borders of adjacent table cells are combined into a single border or kept separate.

**Key values:**
`separate` 
- It is the default value.
- It keeps the borders of each table cells distinct.
- Each cell will have its own border and there may be space between them.
- The space between the borders of the two adjacent cells can be adjusted using the `border-spacing` property.
**For example;**
```CSS
table {
	border-collapse: separate;
	border-spacing: 10px; /* Space between cells */
}
```
`collapse`
- Adjacent borders are merged into a single border.
- There will be no space between the borders of adjacent cells.
**For example;**
```CSS
table {
	border-collapse: collapse;
}
```
> When using `collapse` property, CSS properties like `border-spacing` and `border-radius` do not apply.

