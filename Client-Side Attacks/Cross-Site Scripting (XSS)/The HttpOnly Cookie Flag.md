# The HttpOnly Cookie Flag

The `HttpOnly` flag is a vital safety net against XSS attacks.

When a server logs you in and hands your browser a session cookie, it can attach a special tag called `HttpOnly`. 

This tag tells the browser: "This cookie is strictly for talking to the server over HTTP. Do not let any JavaScript touch this cookie."

If a hacker successfully finds an XSS vulnerability and injects a script that says `Give me the cookie!`, the browser acts like a vault. It blocks the script and refuses to hand over the cookie. 

This prevents the easiest and most devastating outcome of XSS: instant account takeover via cookie theft.

**Where to Look (Golden Points):**
*   **Developer Tools (Storage/Application Tab):** Look at the cookies for the website. Is the "HttpOnly" checkbox ticked for the main session cookie? If it's missing, the site is highly vulnerable to cookie theft via XSS.
*   Remember, `HttpOnly` doesn't stop XSS from happening; it just stops hackers from stealing the cookie. They can still use XSS to act on your behalf or steal passwords you type in.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
