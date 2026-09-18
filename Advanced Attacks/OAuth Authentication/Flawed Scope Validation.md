# Flawed Scope Validation

In OAuth, the `scope` parameter defines exactly what data the Client Application is asking permission to access (e.g., `scope=read_email` vs. `scope=write_posts`).

**The Flaw:**
Vulnerabilities occur when the OAuth Provider (the server holding the data) fails to properly enforce or validate the scopes that were granted.

**The Exploit (Upgrading Scopes):**
1. A hacker creates a malicious application called "Fun Quiz".
2. When the victim uses "Fun Quiz", the hacker's app requests a harmless scope: `scope=read_public_profile`.
3. The victim clicks "Allow" because it seems harmless.
4. The OAuth Provider generates an Access Token for the hacker.
5. The hacker then takes that Access Token and uses it to make an API call to the provider that requires a much higher privilege, like: `POST /api/delete_account`.
6. If the OAuth Provider has flawed validation, it might only check "Is this a valid Access Token?" but forget to check "Does this token actually have the `delete_account` scope?" The malicious action succeeds.

**Where to Look (Golden Points):**
*   **Testing Permissions:** If you are testing an API that uses OAuth tokens, try generating a token with the lowest possible privileges (read-only). Then, use that token to attempt administrative or write actions (POST/DELETE). If the API fails to check the scope attached to the token, you have found a critical privilege escalation.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
