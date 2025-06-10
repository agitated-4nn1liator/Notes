# Browser Support
- Latest version of the browsers support most of the CSS properties, however there are some older browsers that do not support these properties.
- This can result in unexpected behavior of the website on these browsers.
- To check which browser supports the particular CSS property, you can visit [Can I Use](https://caniuse.com/).
- We can also enable some of the recent CSS properties for different browsers that do not support them using [[Prefixing]].
## Flexbox in Safari
In Safari, the gap property of flexbox is not supported. Therefore, it is required to manually add margins to the fields that utilize the gap property of flexbox if there are no gaps applied on the webpage.
To do this, we need to :
- First, check if the gap property applies to the elements on the page using the following JavaScript code:
```js
function checkFlexGap() {
  var flex = document.createElement("div");
  flex.style.display = "flex";
  flex.style.flexDirection = "column";
  flex.style.rowGap = "1px";

  flex.appendChild(document.createElement("div"));
  flex.appendChild(document.createElement("div"));
  
  document.body.appendChild(flex);
  var isSupported = flex.scrollHeight === 1;
  flex.parentNode.removeChild(flex);
  console.log(isSupported);

  if (!isSupported) document.body.classList.add("no-flexbox-gap");
}
checkFlexGap();
```
- Then, manually add appropriate margins to the elements in the CSS and required media queries.
# Image Optimization
- The dimension of the image needs to be twice as much the image will be on the website at its original size(Desktop version).
- **For example,** if the image will 200 pixels wide, then the actual dimension of the image needs to be 400 pixels wide, maintaining the aspect ratio.
- The images also need to be compressed to reduce the file size. To do so, you can use a tool like [Sqoosh](https://squoosh.app/).
- You can also use different formats of images including, but are not limited to, `.png` or `.webp`.
- However, make sure to check if `.webp` is supported by the browsers and if not, we can use a fallback method.
- It can be achieved in HTML:
```HTML
<body>
	<picture>
		<source srcset="path-to-img.webp" type="image/webp" />
		<source srcset="path-to-img.png" type="image/png" />
		/* The browser will decide the best image to display among the above specified sources. */
		
		<img src="path-to-img.webp" alt="alt-text"/>
		/* This image will contain the fallback image, which in this case is the png file. */
	</picture>
```
