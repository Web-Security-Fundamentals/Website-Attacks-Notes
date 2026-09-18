# DOM-Based Open Redirect

An Open Redirect occurs when a website allows a hacker to manipulate a URL parameter to redirect the victim to a malicious external website (like a fake login page). 

In a DOM-based Open Redirect, the redirection logic happens entirely in the frontend JavaScript, not on the server.

**The Vulnerable Code:**
Imagine a website uses a URL parameter to determine where to send the user after they click a "Continue" button:
`site.com/dashboard?returnUrl=/settings`

The JavaScript might look like this:
```javascript
let params = new URLSearchParams(window.location.search);
let redirectPath = params.get('returnUrl'); // The Source

document.getElementById('continueBtn').onclick = function() {
    window.location = redirectPath; // The Sink
};
```

**The Exploit:**
The hacker crafts a link: `site.com/dashboard?returnUrl=https://evil-phishing-site.com`

When the victim clicks the "Continue" button, the JavaScript pulls the hacker's URL from the Source and pushes it directly into `window.location` (the Sink). The victim is instantly teleported away from the safe site and onto the hacker's lookalike phishing page.

**Where to Look (Golden Points):**
*   **Redirection Parameters:** Look for parameters named `url`, `redirect`, `next`, `return`, or `path`. Try changing them to `https://google.com`. If the page redirects you when it loads (or when you click a button), it's vulnerable.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
