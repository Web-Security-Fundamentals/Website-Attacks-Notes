# Identifying Unkeyed Inputs

Finding Unkeyed Inputs is the foundational step of any Web Cache Poisoning attack. You are looking for a hidden string you can pull that changes the page, without the cache noticing.

**The Methodology:**

1.  **Find a Cache:** Confirm the target uses caching (look for `X-Cache: hit` or `Age` headers).
2.  **Add a Cache Buster:** Always test on a unique URL like `/?cb=1234` to avoid poisoning live users.
3.  **Inject Headers/Parameters:** Add obscure headers to your request:
    *   `X-Forwarded-Host: test.com`
    *   `X-Original-URL: /admin`
    *   `X-Rewrite-URL: /test`
4.  **Observe the Response:** Look closely at the HTML response. Did `test.com` appear anywhere? Did the application return an error? Did it redirect you?
5.  **Verify it is Unkeyed:** If your header changed the response, you must verify the cache ignored the header.
    *   Send the request *without* the malicious header.
    *   If you still receive the poisoned response (the one containing `test.com`), you have successfully confirmed the header is unkeyed and you have poisoned your cache buster URL!

**Where to Look (Golden Points):**
*   **Reflection vs Logic:** Unkeyed inputs don't just reflect text for XSS. Sometimes an unkeyed header (like `X-Original-URL: /admin`) will trick the backend into serving an error page or a redirect. If you poison the cache with an error page, you cause a massive Denial of Service, breaking the homepage for everyone.

<br>

# Prevention / Mitigation
*   **Disable Unkeyed Inputs:** The backend should ignore headers like `X-Forwarded-Host` unless they are explicitly required. If they are required, the CDN must be configured to include them in the Cache Key.
*   **Avoid Caching Dynamic Pages:** Only cache truly static assets (images, CSS). Avoid caching HTML pages that dynamically reflect headers or URL parameters.
*   **Audit CDN Configurations:** Regularly test the staging environment to ensure the CDN and the backend framework interpret URL delimiters (like semicolons vs ampersands) in the exact same way.
