# Bypassing Simple XSS Filters

When developers realize they have an XSS problem, they often try to write quick filters that look for words like `<script>` and delete them. Hackers love these filters because they are incredibly easy to bypass.

Browsers are designed to be forgiving and will try to execute code even if it's messy. Hackers abuse this to trick the filter while still giving the browser valid code.

*   **Case tricks:** If the filter blocks `<script>`, try `<ScRiPt>`.
*   **Nesting:** If the filter deletes the word `<script>` once, try `<scr<script>ipt>`. The filter deletes the middle part, leaving behind a perfectly formed `<script>` tag.
*   **Alternative tags:** Hackers don't even need `<script>` tags. They can use image tags: `<img src="fake_image.jpg" onerror="malicious_code()">`. When the image fails to load, the malicious code runs.

**Where to Look (Golden Points):**
*   **Web Application Firewalls (WAFs):** If a site blocks your payload and gives you a "Forbidden" page, they are using a WAF. Try using alternative HTML tags (`<svg>`, `<body>`, `<iframe>`) or encoding your payload to slip past the rules.
*   **Rich Text Editors:** Try switching between "Visual" and "HTML" modes when commenting on a blog or forum. Often, the transition scrambles the filters.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
