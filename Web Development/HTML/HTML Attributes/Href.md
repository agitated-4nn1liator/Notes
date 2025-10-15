#phone-links #email-links
- In HTML, `href` attribute is used within the anchor tags to create hyperlinks.
- Two common types of the `href` attributes are for telephone links and email-links.
## Email Links
`href="mailto"`
- `mailto` link allows users to send email directly from a web page by opening their default email client.
- When a user clicks on the email-link on the page, it automatically triggers the default email-client installed on the user's device and auto-fills the recipient's email address and optionally other fields like subject and body text.
- The basic syntax of the email-link is as follows:
```HTML
<a href="mailto:example@example.com">Send Email</a>
```
You can also include other parameters to pre-fill various fields, such as:
-  **To:** The recipient's email address.
- **Subject:** The subject line of the email.
- **CC:** Additional recipients in carbon copy.
- **BCC:** Additional recipients in blind carbon copy.
- **Body:** The main content of the email.

You can structure a complex `mailto` link as follows:
```HTML
<a href="mailto:example.com?subject=Hi There!&body=This is the body text.">
	Mail Us
</a>
```

**Multiple Recipients:**
We can add multiple recipients by separating email addresses with commas.
**For example:**
```HTML
<a href="mailto:example1@example.com,example2@example.com">Send Email</a>
```
>[!Important]
>While `mailto` links are convenient, they can expose email addresses to spam bots, as they are easily scraped from web pages.
>It is often recommended to use forms with server-side processing for collecting emails to mitigate spam risks.
## Telephone Links
`href="tel"`
- `tel` links are used to initiate phone calls from devices that support them.
- When a `tel` link is clicked, it prompts to call the specified phone number.
- The syntax for a `tel` link is as follows:
```HTML
<a href="tel:+1234567890">Call Us</a>
```
> It is essential to ensure that the phone number is formatted correctly, including country codes to avoid dialing issues.

