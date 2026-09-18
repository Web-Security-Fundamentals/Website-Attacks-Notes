# DOM vulnerabilities via postMessage()

Modern web applications often need to communicate between different windows, tabs, or iframes. Because the Same-Origin Policy (SOP) blocks them from directly reading each other's data, HTML5 introduced `window.postMessage()`.

`postMessage()` allows an iframe on `evil.com` to send a text message to the main window on `bank.com`.

**The Vulnerability:**
To receive a message, the receiving website (`bank.com`) must set up an event listener in its JavaScript:
`window.addEventListener('message', function(e) { ... })`

The most critical security rule for `postMessage` is that the receiver **must verify who sent the message** before trusting the data.

**The Flaw (Missing Origin Check):**
Many developers write the listener like this:
```javascript
window.addEventListener('message', function(e) {
    // The developer forgot to check e.origin! They trust everyone!
    document.getElementById('status').innerHTML = e.data; // Sink
});
```

**The Exploit:**
The hacker creates `evil.com` and embeds `bank.com` in an iframe. The hacker's site sends a malicious message to the iframe:
`bankWindow.postMessage("<img src=x onerror=alert(1)>", "*")`

The vulnerable listener on `bank.com` receives the message, doesn't check where it came from (the Origin), and dumps the malicious payload directly into `innerHTML`, triggering DOM XSS.

**Where to Look (Golden Points):**
*   **Global Listeners:** In the browser Developer Tools, use the Global Listeners tab to find `message` events. Look at the code. If the very first line inside the function isn't an `if (event.origin !== "https://trusted.com") return;` check, the site is vulnerable to cross-origin exploitation.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
