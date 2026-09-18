# OAuth and Password Reset Collisions

Integrating OAuth into an existing application that already has standard username/password logins often creates dangerous edge cases.

**The Scenario:**
A victim uses "Log in with Google" to create their account. Because they used Google, they never actually set a password on the target website. The website's database simply has a blank password field for them.

**The Flaw:**
The developer forgets to disable the "Forgot Password" feature for users who registered via OAuth.

**The Exploit:**
1. The hacker clicks "Forgot Password" on the target website and enters the victim's Gmail address.
2. The website emails a reset link to the victim.
3. If the hacker has found a way to intercept the email (via Host Header Injection or a compromised email server), they click the link.
4. The hacker sets a new password for the victim's account.
5. Now, the victim can still log in with Google, but the hacker can *also* log in using the email and the newly set password. The hacker has silent, persistent access to the account.

**Where to Look (Golden Points):**
*   **The Edge Cases:** Always test the standard features (password reset, email change, 2FA setup) on an account that was created *exclusively* via OAuth. Developers frequently forget to write logic to handle these mixed-state accounts, leading to bypasses.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
