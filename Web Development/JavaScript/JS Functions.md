# `prompt()`
- The `prompt()` function in JavaScript displays a dialog box that asks the user for input and returns the user's response as a string. 
- It is commonly used for simple input collection directly within the browser.

> [!Note]
> `prompt()` will return a string.

**For example:**
```js
let userInput = prompt(message, defaultText);
```
- `message` (optional): The text shown to the user explaining what input is requested.
- `defaultText` (optional): A pre-filled value in the input field that the user can edit or accept.

**How it works:**
- When `prompt()` is called, a dialog box appears with a message, an input box, and "OK" and "Cancel" buttons.
- If the user enters text and clicks "OK," the input is returned as a string.
- If the user clicks "Cancel" or closes the dialog, the return value is `null`.

**Notes:**
- The dialog is modal, meaning it blocks interaction with the rest of the page until the prompt is closed.
- Always validate and handle user input, as it can be empty or `null`.
- Most modern applications use custom forms for input, but `prompt()` remains useful for quick, simple inputs or demonstrations.

