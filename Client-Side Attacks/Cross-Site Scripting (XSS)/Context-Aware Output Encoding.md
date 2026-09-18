# Context-Aware Output Encoding

The ultimate way to fix XSS is by "encoding" user input before putting it on the screen. Encoding turns dangerous characters into safe, plain text. For example, the dangerous `<` bracket becomes `&lt;`. The browser just displays it as text instead of interpreting it as code.

However, you can't just use one type of encoding everywhere. You must use "Context-Aware" encoding. This means you have to look at *where* (the context) the user's input is being placed.

*   If the input is going between normal HTML tags (like `<p> INPUT </p>`), you need HTML encoding.
*   If the input is going inside an HTML attribute (like `<input value="INPUT">`), you need attribute encoding.
*   If the input is being placed directly inside a JavaScript block, HTML encoding won't protect you; you need JavaScript Unicode encoding.

If a developer uses the wrong type of encoding for the context, a hacker can easily break out and achieve XSS.

**Where to Look (Golden Points):**
*   **Hidden Inputs:** Look at the page source. Are your inputs being reflected inside `<input type="hidden">` tags? Try injecting quotes `"` or `'` to see if you can break out of the attribute.
*   **Script Blocks:** Look for your input being reflected directly inside `<script>` tags, especially in analytics or tracking code. This is notoriously hard for developers to encode correctly.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
