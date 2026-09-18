# Cache Keys and Unkeyed Inputs

To understand Cache Poisoning, you must understand how a cache decides if two requests are asking for the same file.

**The Cache Key (What the Cache Cares About):**
The cache creates a "Key" to identify a saved page. Usually, the key is composed of:
1. The Domain (`Host: bank.com`)
2. The Path (`/index.html`)

If a request matches the Cache Key exactly, the cache serves the saved copy.

**Unkeyed Inputs (What the Cache Ignores):**
An HTTP request contains dozens of other headers (`User-Agent`, `X-Forwarded-Host`, `Cookie`, `Origin`). 
The cache is configured to ignore these headers. It says, "I don't care what browser you are using (User-Agent), if you ask for `/index.html`, you get the same `/index.html` as everyone else." 

These ignored headers are called **Unkeyed Inputs**.

**The Vulnerability:**
The entire attack relies on finding an Unkeyed Input that the *backend server* actually uses to generate the HTML. If the cache ignores it, but the backend uses it, you have the recipe for Web Cache Poisoning.

**Where to Look (Golden Points):**
*   **The Cache Buster:** When hunting for poisoning, you must ensure you don't accidentally poison the live homepage and attack real users. You use a "Cache Buster"—a unique parameter added to your URL (e.g., `/?cb=hacker123`). Because the URL path is part of the Cache Key, this creates a safe, isolated cache slot just for your testing.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
