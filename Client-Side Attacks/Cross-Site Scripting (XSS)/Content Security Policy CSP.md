# Content Security Policy (CSP)

A Content Security Policy (CSP) is like an extremely strict bouncer for a web browser. It is a set of rules the website sends to the browser that says exactly what code is allowed to run on the page.

Normally, if a hacker injects a malicious script via XSS, the browser blindly trusts it and runs it. 

But if the website has a strong CSP, the bouncer steps in. The CSP tells the browser: "Only run scripts that come directly from our own trusted server. Block anything else." 

So, when the hacker injects their script, the browser checks the CSP rules, sees the script isn't on the guest list, and blocks it from executing. It doesn't fix the underlying vulnerability, but it completely stops the hacker from dealing any damage.

**Where to Look (Golden Points):**
*   **Browser Developer Console:** Open the console (F12). If you try to execute an XSS payload and see a bright red error saying "Refused to execute inline script because it violates the Content Security Policy," you know CSP is active.
*   **Security Headers:** Use a proxy like Burp Suite to look at the HTTP responses. Look for the `Content-Security-Policy` header to analyze how strict the rules actually are. Often, developers configure them poorly, leaving loopholes for hackers to exploit.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
