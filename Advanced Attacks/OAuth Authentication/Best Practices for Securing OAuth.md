# Best Practices for Securing OAuth

Securing OAuth requires strict validation on both the Client Application side and the OAuth Provider side.

**1. Exact `redirect_uri` Matching:**
The OAuth Provider MUST require the developer to register the exact, absolute URL (e.g., `https://gamingforum.com/callback`). The provider must perform a 100% exact string match when a request comes in. No wildcards, no subdomains, no regex. If it doesn't match perfectly, reject the request.

**2. Mandatory `state` or PKCE:**
The Client Application MUST generate a cryptographically secure, unguessable `state` token (or use the modern PKCE extension) for every single login attempt to prevent CSRF and authorization code interception.

**3. Never Use Implicit Grant:**
The Implicit Grant (returning tokens in the URL) is officially deprecated. Modern SPAs should use the Authorization Code grant with PKCE (Proof Key for Code Exchange), which prevents hackers from using stolen authorization codes even if they intercept them.

**4. Verify Email Status:**
Client Applications must explicitly check the `email_verified` flag provided by the OAuth Provider before linking an OAuth account to an existing local account.

**Where to Look (Golden Points):**
*   **As a Tester:** OAuth is a complex dance between three parties (User, Client, Provider). To find vulnerabilities, you must map out exactly what data is passed at each step (codes, tokens, URIs, states) and attempt to tamper with, remove, or replay each piece of data independently.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
