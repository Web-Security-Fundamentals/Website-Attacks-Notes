# Why WAFs Fail Against DOM Attacks

A Web Application Firewall (WAF) is a security guard that sits in front of the web server. It inspects every HTTP request coming in, looking for malicious payloads like `<script>` or `UNION SELECT`. If it sees one, it blocks the request.

WAFs are practically useless against many DOM-based attacks.

**The Reason: The Fragment Identifier (#)**

As mentioned, the core of many DOM attacks is the URL fragment (the part after the `#`, like `#payload=<script>`). 

**It is a fundamental rule of internet protocols that the browser NEVER sends the fragment identifier to the server.** 

1.  The hacker sends the victim a link: `https://bank.com/#<script>alert(1)</script>`
2.  The victim clicks it.
3.  The browser reaches out to the server, but it strips off the hash. It only requests: `GET / HTTP/1.1 Host: bank.com`.
4.  The WAF inspects the request. It sees a perfectly normal request for the homepage. It allows it.
5.  The server returns the safe HTML and JavaScript.
6.  Once the page loads in the browser, the frontend JavaScript looks at the URL bar, sees the `#<script>`, pulls it in, and executes it.

The WAF failed because it literally never saw the payload. The payload stayed entirely on the victim's computer.

**Where to Look (Golden Points):**
*   **Bypassing Filters:** If you are testing a site and getting blocked by a WAF on every parameter (like `?search=payload`), try moving your payload to the hash (`#search=payload`). If the site's JavaScript happens to read from the hash as a fallback, you will bypass the WAF completely.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
