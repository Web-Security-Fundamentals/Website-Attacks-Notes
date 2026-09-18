# What is a 'Sink'?

If the "Source" is where the malicious data enters the application, the "Sink" is where the data explodes.

A Sink is a dangerous JavaScript function or DOM object that can execute code or render HTML. If a developer takes untrusted data from a Source and passes it directly into a Sink without cleaning it first, a vulnerability is born.

**Common Dangerous Sinks:**

**1. Execution Sinks (Lead to DOM XSS):**
*   `eval()`: The most dangerous function in JavaScript. It takes any string and executes it as raw code. If data reaches `eval()`, it's instant XSS.
*   `setTimeout()` and `setInterval()`: Can execute strings of code after a delay.

**2. HTML Sinks (Lead to DOM XSS):**
*   `document.write()`: Writes raw HTML directly to the page.
*   `element.innerHTML`: Replaces the HTML inside a specific element. If you pass `<script>alert(1)</script>` into `innerHTML`, the browser renders it.

**3. Navigation Sinks (Lead to Open Redirects):**
*   `location.href` or `window.location`: If you pass a URL into these, the browser redirects the user. If a hacker controls this, they can redirect the user to a phishing site.

**Where to Look (Golden Points):**
*   **The Flow (Taint Tracking):** Finding DOM flaws is about tracing the path of data. You find a Source (e.g., `location.hash`), and you follow that variable through the JavaScript code. If that variable eventually gets pushed into `innerHTML` (the Sink), you have found an exploitable path.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
