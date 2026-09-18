# Account Takeover via Cache Deception

Stealing private messages is bad, but achieving a full Account Takeover (ATO) is the ultimate goal. Hackers use Web Cache Deception to steal the keys to the kingdom: Session Tokens.

**The Flaw (Tokens in the Page):**
Many modern web applications (especially Single Page Applications or those using Anti-CSRF measures) embed sensitive security tokens directly into the HTML of the page.
`<script> var csrf_token = "SECRET_TOKEN_XYZ123"; </script>`
Or they might include an API key:
`<meta name="api-key" content="ABC_123_SECRET">`

**The Exploit:**
1. The hacker finds that the `/dashboard` page is vulnerable to Web Cache Deception and contains the user's secret CSRF token and API key in the HTML.
2. The hacker sends the victim a link: `site.com/dashboard/pixel.jpg`.
3. The victim visits the link. The Cache saves the victim's personalized dashboard HTML (including their secret tokens).
4. The hacker immediately visits `site.com/dashboard/pixel.jpg`. The Cache serves them the victim's dashboard.
5. The hacker reads the HTML source code, copies the victim's `SECRET_TOKEN_XYZ123`, and uses it to forge an authorized request to change the victim's email address or password, completely taking over the account.

**Where to Look (Golden Points):**
*   **Hunting for Secrets:** Once you successfully cache a dynamic page, don't just look for PII (names, emails). View the page source and actively search for `token`, `key`, `session`, or `auth`. If security tokens are embedded in the cached HTML, it is an instant ATO.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
