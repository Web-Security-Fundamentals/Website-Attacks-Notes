# Performing Actions via XSS

Yes, and this is what makes XSS so devastating. 

Sometimes, developers protect session cookies by making them "HttpOnly". This means JavaScript cannot read the cookie. Hackers can no longer just steal your VIP pass.

However, XSS allows the hacker to run a script *inside* your browser. The hacker doesn't need to steal your cookie; they just write a script that silently clicks buttons and submits forms in the background. Because the requests are coming from your browser, the browser automatically attaches your protected cookie to the request. 

To the server, it looks exactly like you willingly clicked "Change Password" or "Transfer Money". 

**Where to Look (Golden Points):**
*   **Account Settings:** Hackers will use XSS to silently change your email address to their own, allowing them to use the "Forgot Password" feature to take over your account later.
*   **Admin Panels:** If a hacker gets XSS on an admin dashboard, they will write a script that silently creates a new admin account for themselves as soon as the real admin logs in.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
