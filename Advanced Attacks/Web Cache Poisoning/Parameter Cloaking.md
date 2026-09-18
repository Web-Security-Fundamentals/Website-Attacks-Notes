# Parameter Cloaking

Parameter Cloaking is a highly advanced caching attack. Instead of using obscure HTTP headers, it abuses how different servers parse standard URL parameters.

**The Flaw:**
A URL parameter looks like `?name=Alice&id=1`.
Frameworks have different rules for what delimiter separates parameters. While `&` is standard, some older frameworks (like Ruby on Rails) allow semicolons (`;`) to separate parameters.

**The Cache Mismatch:**
The Cache only understands `&` as a separator.
The Backend understands both `&` and `;`.

**The Exploit:**
1. The hacker wants to inject XSS into the `name` parameter on the homepage.
2. If they just send `/?name=<script>`, the cache includes the payload in the Cache Key. It's safe; no one else will visit that exact weird URL.
3. The hacker sends: `/?cb=123;name=<script>`
4. **The Cache:** The cache doesn't understand semicolons. It thinks the entire string `cb=123;name=<script>` is just the value of the `cb` parameter. It saves it under the Cache Key: `/?cb=...`
5. **The Backend:** The backend (Ruby) sees the semicolon. It splits the parameters. It sees `cb=123` AND `name=<script>`. It reflects the XSS payload into the HTML.
6. The cache saves the poisoned HTML under the seemingly harmless `cb` key. 

By hiding (cloaking) the malicious parameter behind a delimiter the cache doesn't understand, the hacker forces the backend to execute an unkeyed payload!

**Where to Look (Golden Points):**
*   **Fuzzing Delimiters:** Try replacing the `&` in URLs with semicolons `;`, commas `,`, or URL-encoded newlines `%0a`. If the backend still processes the second parameter, but the cache ignores it, you have found a parameter cloaking vulnerability.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
