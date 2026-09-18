# Password Reset Poisoning

This is the most famous and devastating exploit of a Host header vulnerability. It allows a hacker to steal the password reset token of any user on the platform.

**The Flaw:**
When you click "Forgot Password", the server generates a secret, random token and emails you a link to reset your password. 
To build that link, the server needs to know its own domain name. Many developers lazily grab the domain name directly from the HTTP `Host` header provided in the request.

**The Exploit:**
1. The hacker intercepts the password reset request for `victim@email.com`.
2. The hacker modifies the Host header in the intercepted request:
   `Host: evil-hacker-site.com`
3. The server processes the request. It generates a valid secret token for the victim (e.g., `123xyz`).
4. The server builds the email: "Click here to reset your password: `https://[HOST_HEADER_VALUE]/reset?token=123xyz`".
5. Because the hacker poisoned the header, the email sent to the victim says:
   `https://evil-hacker-site.com/reset?token=123xyz`

When the victim opens their email and clicks the link, they aren't taken to the bank. Their browser visits the hacker's website, inadvertently handing the secret token directly to the hacker in the URL. The hacker uses the token to reset the victim's password.

**Where to Look (Golden Points):**
*   **Intercept the Reset:** The very first thing you do when testing an application is intercept the "Forgot Password" request and change the Host header to your own Burp Collaborator or Ngrok URL. If you receive a ping, the site is vulnerable.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
