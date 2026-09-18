# Poisoning Specific Static Files

Poisoning a dynamic HTML page is good, but poisoning a static JavaScript (`.js`) file is the holy grail. A single `.js` file is often loaded on *every single page* of a website. Poisoning it guarantees total site compromise.

**The Flaw (Dynamic Static Files):**
Normally, a server just reads a `.js` file from the hard drive and sends it. You can't poison that.
However, some websites use backend frameworks to dynamically generate or concatenate their JavaScript files on the fly. 

If a `.js` file is generated dynamically, the backend might use an Unkeyed Header to build it.

**The Exploit:**
1. The hacker finds a dynamic JavaScript file: `/assets/bundle.js`.
2. The hacker discovers it reflects the `X-Forwarded-Host` header inside the JavaScript code (e.g., defining an API endpoint).
   `var apiUrl = "https://[X-FORWARDED-HOST-VALUE]/api";`
3. The hacker sends the request:
   `GET /assets/bundle.js`
   `X-Forwarded-Host: evil.com"; alert(1); //`
4. The backend generates the poisoned JavaScript:
   `var apiUrl = "https://evil.com"; alert(1); // /api";`
5. The cache saves this poisoned `.js` file.
6. Every user on the website downloads the file, and the browser executes the `alert(1)` payload.

**Where to Look (Golden Points):**
*   **Hunting Dynamic JS:** Always run Param Miner on `.js` and `.css` files. Developers often use headers to dynamically set paths inside CSS files (`url(https://header-value/img.png)`) or API routes in JS files.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
