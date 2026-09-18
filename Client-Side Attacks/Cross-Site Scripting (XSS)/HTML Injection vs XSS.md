# HTML Injection vs. XSS

These two attacks are very similar because they both involve a hacker injecting code into a webpage, but the impact is different.

**HTML Injection:** The hacker can inject structural HTML tags (like big `<h1>` headers, images, or links) into the page, but the website successfully blocks them from running JavaScript. 
A hacker might use this to make the webpage look broken, or more dangerously, to inject a fake login form that looks identical to the real one to steal passwords.

**XSS (Cross-Site Scripting):** The hacker can inject active logic (JavaScript). 
With XSS, they can do everything HTML injection can do, but they can also steal cookies, click buttons on your behalf, and secretly read data from the page. XSS is much more dangerous.

**Where to Look (Golden Points):**
*   **Markdown Editors & Rich Text Boxes:** Websites that let you format text (bold, italics, links) often try to filter out bad HTML. Look for ways to break their filters to inject raw HTML.
*   **Email Templates:** If a site lets you customize an email template, try injecting HTML.
*   If you find HTML injection, always push harder to see if you can upgrade it to XSS by finding a bypassed event handler (like `onload`).

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
