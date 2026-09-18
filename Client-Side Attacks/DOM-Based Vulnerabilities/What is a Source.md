# What is a 'Source'?

In the world of DOM hacking, the attack always starts at a "Source."

A Source is a JavaScript property that allows a hacker to introduce their malicious input (the payload) into the application. It is the entry point.

If a developer writes JavaScript that reads data from a Source, they are taking untrusted data from the user and bringing it into their code.

**Common DOM Sources:**
1.  `location.search`: Reads the query parameters of the URL (e.g., `?name=Hacker`).
2.  `location.hash`: Reads the fragment of the URL (e.g., `#section2`). As mentioned, this is a favorite for hackers because the payload never touches the server logs.
3.  `document.referrer`: Reads the URL of the website the user just came from.
4.  `window.name`: A property that persists across different pages in the same tab.
5.  `document.cookie`: Reading data stored in the user's cookies.

**The Hacker's Goal:**
To find a DOM vulnerability, a hacker must first find a JavaScript function on the page that pulls data from one of these Sources.

**Where to Look (Golden Points):**
*   **Developer Tools:** Open the browser's Developer Tools, go to the Debugger/Sources tab, and search the JavaScript files for keywords like `location.hash` or `location.search`. This tells you exactly where the application is listening for your input.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
