# Preventing Web Cache Poisoning

Preventing Cache Poisoning is incredibly difficult because it requires perfect synchronization between the backend developers and the infrastructure (CDN) engineers.

**1. Disable Unkeyed Inputs (The Best Defense):**
The backend application should simply ignore any obscure headers it doesn't strictly need (`X-Forwarded-Host`, `X-Original-URL`, `X-Host`). If the application doesn't use the header to generate content, it cannot reflect a payload.

**2. Strict Cache Keys:**
If the backend application absolutely MUST use a header (like `X-Forwarded-Host`) to generate the page, the CDN configuration must be updated to include that header in the Cache Key. 
If the header is part of the key, a hacker injecting `evil.com` will only poison a unique cache slot that no legitimate user will ever visit.

**3. Disable Caching for Dynamic Content:**
Caching should ideally be restricted to purely static files (images, hardcoded JS/CSS). Dynamic HTML pages, or scripts that are generated on the fly using user input, should use `Cache-Control: private, no-store` headers to ensure they are never cached.

**Where to Look (Golden Points):**
*   **As a Tester:** Don't just look for XSS. Cache poisoning can be used for Open Redirects (poisoning a 301 redirect response) or Denial of Service (poisoning a 404 error page over the homepage). Any unkeyed reflection, even if it's not scriptable, can be weaponized if a cache is involved.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
