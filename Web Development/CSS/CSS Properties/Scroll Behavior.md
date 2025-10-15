- Is allows developers to control the scrolling behavior of the webpage or a scrollable container when navigating to anchor links.
- It determines whether the scroll position should change abruptly or smoothly animate when a user clicks on a link that targets an anchor element in the same web page.
- The syntax for `scroll-behavior` is as follows:
```CSS
scroll-behavior: auto | smooth;
```
where, 
- `auto`: This is the default value. It causes the scroll position to jump directly to the target without any animation.
- `smooth`: This provides a smooth scrolling effect while moving from the current scroll position to the target scroll position within the page.
# Browser Support
The `scroll-behavior` is supported in most modern browser, including:
- Chrome (version 61 and above)
- Firefox (version 38 and above)
- Safari (version 15.4 and above)
- Edge (version 79 and above)

However, it is not supported in the older versions of the browser. .
In that case, we need to implement a fallback system or an alternative way for smooth scrolling by using JavaScript.
To do so, we need to include the following code:
```JS
// Smooth scrolling animation

const allLinks = document.querySelectorAll("a:link"); 
// Selects all <a> tags with href attributes

allLinks.forEach(function (link) {
  link.addEventListener("click", function (e) {
    e.preventDefault();
    const href = link.getAttribute("href");
    // console.log(href);
    
    // Scroll back to top
    if (href == "#")
      window.scrollTo({
        top: 0,
        behavior: "smooth",
      });
  
    // Scroll to other links
    if (href !== "#" && href.startsWith("#")) {
      const sectionEl = document.querySelector(href);
      sectionEl.scrollIntoView({ behavior: "smooth" });
    }
  });
});
```