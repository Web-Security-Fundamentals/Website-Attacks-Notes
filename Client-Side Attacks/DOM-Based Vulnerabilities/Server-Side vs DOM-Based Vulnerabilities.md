# Server-Side vs. DOM-Based Vulnerabilities

To understand DOM vulnerabilities, you have to understand where the code is actually running.

**Server-Side Vulnerabilities (The Traditional Way):**
Imagine you search for "Shoes" on a website. The browser sends the word "Shoes" across the internet to the server. The backend server (using PHP or Python) takes the word "Shoes", stitches it into an HTML page (`<h1>Results for Shoes</h1>`), and sends the finished HTML back to you. If the server doesn't sanitize your input, you get Reflected XSS. The attack happens on the backend.

**DOM-Based Vulnerabilities (The Modern Way):**
Modern websites (like React or Angular apps) try to be fast by doing the heavy lifting directly in your browser. 
When you search for "Shoes", the word "Shoes" goes into the URL: `site.com/search#q=Shoes`. 
The server doesn't care about the search. It just sends a blank HTML page and a massive JavaScript file. 

The JavaScript runs *inside your browser*. It looks at the URL, extracts the word "Shoes" from the `#q=`, and uses JavaScript commands to dynamically draw the words onto the screen.

A DOM-based vulnerability happens entirely inside the victim's browser. The malicious payload is read by the frontend JavaScript and executed locally, without the backend server ever seeing or processing the malicious code.

**Where to Look (Golden Points):**
*   **The Fragment Identifier (`#`):** Data after the `#` in a URL (the fragment or hash) is never sent to the server. If a website takes data from the `#` and does something with it, any vulnerability found there is guaranteed to be 100% DOM-based.

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
