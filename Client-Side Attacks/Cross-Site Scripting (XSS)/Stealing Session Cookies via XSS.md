# Stealing Session Cookies via XSS

Session cookies are like digital VIP passes. Once you log in to a site, the server gives your browser a cookie. Every time you click a new page, your browser shows the cookie, proving you are already logged in.

If a hacker finds an XSS vulnerability, the very first thing they will try to do is steal that cookie. 

The hacker injects a simple JavaScript payload into the site. When your browser runs the script, the script asks the browser for your `document.cookie` (your VIP pass). The script then silently reaches out to the hacker's server and hands over the cookie. 

The hacker takes your cookie, puts it in their own browser, and suddenly they are logged into your account without ever knowing your username or password.

**Where to Look (Golden Points):**
*   **Stored XSS locations:** Hackers love placing cookie-stealing scripts in highly trafficked areas, like popular forum threads or the bio of a famous user profile.
*   **Admin Dashboards:** Hackers will submit a malicious support ticket hoping a site admin opens it. Stealing an admin's cookie gives them full control over the website.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
