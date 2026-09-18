# DOM-Based XSS

DOM XSS is the most famous DOM-based vulnerability. It happens when an application contains some client-side JavaScript that processes data from an untrusted Source in an unsafe way, usually by writing that data to a dangerous Sink.

**The Vulnerable Code:**
Imagine a website has a greeting feature. The URL is `site.com/welcome#name=John`.
The frontend developer writes this JavaScript:
```javascript
let userName = window.location.hash.split('=')[1]; // The Source
let greetingDiv = document.getElementById('greeting');
greetingDiv.innerHTML = "Welcome back, " + userName + "!"; // The Sink
```

**The Exploit:**
1.  The hacker creates a malicious link: `site.com/welcome#name=<img src=x onerror=alert('Hacked')>`
2.  They send this link to a victim.
3.  The victim clicks the link.
4.  The browser loads `site.com`. The server sends back the normal, safe HTML.
5.  The victim's browser runs the JavaScript. It pulls the malicious `<img>` tag from the URL hash (the Source).
6.  It dumps that malicious tag directly into `innerHTML` (the Sink).
7.  The browser sees the new `<img>` tag, tries to load the fake image 'x', fails, triggers the `onerror` event, and executes the hacker's JavaScript.

**Where to Look (Golden Points):**
*   **No Network Traffic:** Unlike Stored or Reflected XSS, the payload in a DOM XSS attack (using the `#` hash) often never appears in Burp Suite's HTTP history. You have to hunt for it by analyzing the JavaScript directly in the browser's Developer Tools.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
