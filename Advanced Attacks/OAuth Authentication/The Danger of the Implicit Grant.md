# The Danger of the Implicit Grant

The OAuth flow described earlier (using a secret Authorization Code) is called the "Authorization Code Grant." It is highly secure because the final Access Token is only ever handled by the backend servers.

**The Flaw (Implicit Grant):**
Years ago, Single Page Applications (SPAs) built with JavaScript (like React or Angular) couldn't easily use backend servers. To accommodate them, OAuth created the "Implicit Grant" type.

Instead of sending a secret code that must be traded, the Implicit Grant tells the OAuth provider to send the highly sensitive Access Token *directly in the URL* back to the user's browser.

Example: `gamingforum.com/callback#access_token=SUPER_SECRET_TOKEN`

**The Exploits:**
Because the Access Token is exposed in the browser, it is vulnerable to massive amounts of attacks:
1.  **Browser History:** The token is saved in the user's browser history. Anyone who uses the computer later can steal it.
2.  **Referer Headers:** If the callback page loads an external image or script, the browser might leak the URL (including the token) to the external server via the HTTP `Referer` header.
3.  **XSS:** If the gaming forum has a Cross-Site Scripting vulnerability anywhere on the domain, the hacker's JavaScript can easily read the URL and steal the Access Token.

**Where to Look (Golden Points):**
*   **response_type=token:** Look at the initial redirect URL. If it says `response_type=token` instead of `response_type=code`, the application is using the dangerously outdated Implicit flow. You can exploit this by combining it with XSS or open redirects to steal the token directly.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
