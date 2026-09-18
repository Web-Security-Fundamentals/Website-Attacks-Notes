# DOM-Based Cookie Manipulation

Cookies are usually set by the backend server using HTTP headers. However, frontend JavaScript can also read and write cookies using the `document.cookie` object.

If a developer allows untrusted data to write to `document.cookie`, it creates a DOM-based Cookie Manipulation vulnerability.

**The Vulnerable Code:**
Imagine a site that lets you choose a theme color, and saves it in a cookie so it remembers your choice next time:
`site.com/home?theme=dark`

```javascript
let params = new URLSearchParams(window.location.search);
let userTheme = params.get('theme'); // The Source
document.cookie = "themeColor=" + userTheme; // The Sink
```

**The Exploit:**
The hacker isn't going to just change the color. They want to change the victim's session.
They craft a link: `site.com/home?theme=dark; sessionID=HACKERS_SESSION`

When the victim clicks the link, the JavaScript writes the cookie. But because the hacker injected a semicolon (`;`), which separates cookie values, they trick the browser into creating a brand new cookie called `sessionID` with the hacker's value. 

This forces the victim to be logged into the hacker's account (a Session Fixation attack), or can be used to overwrite security tokens.

**Where to Look (Golden Points):**
*   **Tracking and Preferences:** Look at how a site handles language preferences (`?lang=en`), tracking IDs, or display settings. If these are saved to cookies via JavaScript, try injecting semicolons and creating your own fake cookies to see if they stick.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
