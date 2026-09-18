# Blind XSS

Blind XSS is a stealthy attack where you fire your payload into the dark and wait, hoping it hits someone later.

Normally with XSS, you see your payload execute on the screen immediately. But with Blind XSS, you inject your payload into a part of the website that you cannot see. 

For example, you submit a payload into a "Contact Customer Support" form. You hit submit, and the site says "Thanks for your message!" You don't see any XSS.

However, the payload is saved in the database. Days later, a highly privileged customer support admin logs into their private, internal dashboard to read your message. When they open it, your XSS payload executes in *their* browser. 

Since you aren't there to control it, you use a special payload that silently steals the admin's cookies or takes a screenshot of their internal dashboard, and emails it back to you.

**Where to Look (Golden Points):**
*   **Feedback/Contact Forms:** Any form that gets reviewed by a human later.
*   **Error Logs:** Trigger fake errors by injecting XSS into User-Agent headers, hoping an admin looks at the logs later.
*   **Payment & Order Details:** Putting payloads in shipping addresses or order notes that warehouse staff will view on their internal systems.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
