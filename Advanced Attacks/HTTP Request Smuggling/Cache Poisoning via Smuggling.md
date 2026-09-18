# Cache Poisoning via Smuggling

We discussed Cache Poisoning via the Host header, but using Request Smuggling makes it infinitely more devastating because it doesn't rely on the application reflecting the Host header.

**The Goal:**
The hacker wants to replace a heavily trafficked page (like the main `main.js` file) with malicious code inside the Front-End Web Cache.

**The Exploit:**
The hacker smuggles a request for a page they control, but they use the URL of the page they want to poison.

```http
POST / HTTP/1.1
...headers...

0

GET /hacker-controlled-page HTTP/1.1
Host: bank.com

```

**The Collision:**
1. The smuggled `GET /hacker-controlled-page` is left on the pipe.
2. An innocent user requests a critical file: `GET /main.js`.
3. The Front-End (which runs the cache) sees the user asking for `/main.js`. It gets ready to save the response under the key `/main.js`.
4. The user's request crashes into the smuggled request. The Back-End *ignores* the user's request and processes the smuggled one, returning the content of `/hacker-controlled-page`.
5. The Front-End cache receives the response. Because it thought it asked for `/main.js`, it takes the hacker's malicious content and caches it as `/main.js`!
6. For the next week, anyone who visits the site downloads the hacker's malware.

**Where to Look (Golden Points):**
*   **Static Assets:** Hackers target static files (JS, CSS, images) for cache poisoning because they are cached for long periods and are executed by every visitor's browser.

<br>

# Prevention / Mitigation
*   **Use HTTP/2 End-to-End:** HTTP/2 uses a binary framing mechanism that relies on explicit lengths, making the ambiguities of `Transfer-Encoding` vs `Content-Length` impossible.
*   **Reject Ambiguous Requests:** Configure the front-end server to aggressively drop any request that contains both a `Content-Length` and a `Transfer-Encoding` header, as this is a massive red flag.
*   **Normalize Frontend/Backend:** Ensure the load balancer and the backend application use the exact same server software, or strictly enforce standard HTTP/1.1 RFC compliance across the entire infrastructure chain.
