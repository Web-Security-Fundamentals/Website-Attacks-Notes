# Dynamic Client Registration (SSRF and Hijacking)

In standard OAuth, a developer goes to Facebook's developer portal, manually creates an app, and receives a hardcoded `client_id` and `client_secret`.

However, in massive, decentralized systems (like OpenID Connect networks), this is automated using a feature called Dynamic Client Registration. A third-party app can send an API request to the OAuth provider and say, "Hi, I'm a new app, please automatically generate a `client_id` for me."

**The Flaws:**
1.  **SSRF (Server-Side Request Forgery):** When registering dynamically, the client provides a `logo_uri` (a link to their app's icon). The OAuth provider's server often reaches out to download that image. A hacker can provide an internal IP address (like `169.254.169.254`) as the `logo_uri` to perform an SSRF attack against the OAuth provider.
2.  **Trust Issues:** If the OAuth provider doesn't strictly verify *who* is dynamically registering, a hacker can register hundreds of malicious clients, spamming the system or trying to mimic legitimate applications to trick users into granting permissions.

**Where to Look (Golden Points):**
*   **The /.well-known/ URL:** Look for the OAuth configuration file, usually located at `/.well-known/openid-configuration`. Read the JSON. If you see an endpoint listed for `registration_endpoint`, the server supports Dynamic Registration. Send a POST request to it and try injecting SSRF payloads into the URL fields.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
