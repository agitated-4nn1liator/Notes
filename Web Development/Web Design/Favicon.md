A favicon is a small image displayed next to the page title in the web browser tab.
> Since a favicon is a small image, so it should be a simple image with high contrast.
---

![[Favicon example.jpg]]

**Source:** https://www.w3schools.com/html/html_favicon.asp
# Including Favicons in HTML Pages
## Desktop
To include a favicon in HTML, we need to specify a link element pointing to the icon itself in `<head>` tag.
**For example:**
```HTML
<head>
	<link rel="icon" href="path-to-image.png" />
	/* The dimensions of the image can be 64X64 pixels */*
</head>
```
The above code will add the favicon to our webpage in desktop.
## Apple Touch Icon
- Websites can be marked as favorite in many devices.
- In Apple iOS, Apple Icon is the visual representation of your website when it is being accessed by the home screen.
- To add the apple touch icon in the HTML document:
```HTML
<head>
	<link rel="apple-touch-icon" href="path-to-image.png" />
	/* The dimensions of the image can be 180X180 pixels */*
</head>
```
## Android
Adding an icon for android is a little bit tricky. To do that we need to use [[Web App Manifests]].
We need to create a new file with an extension of `.manifest` which will include the details of the icon.
To do so, create a file called `manifest.webmanifest` in the root directory of your project. And inside the `manifest.webmanifest` file, include the following lines:
```webmanifest
{
  "icons": [
    { "src": "img/favicon-192.png", "type": "image/png", "sizes": "192x192" },
    { "src": "img/favicon-512.png", "type": "image/png", "sizes": "512x512" }
  ]
}
```
After creating the manifest file, go into the HTML and include the link to the manifest file.
```HTML
<head>
	<link rel="manifest" href="manifest.webmanifest" />
```