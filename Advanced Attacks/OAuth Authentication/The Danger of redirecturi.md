# The Danger of redirect_uri

When the gaming forum redirects you to Facebook, it has to tell Facebook where to send you back after you click "Yes." It does this using a parameter in the URL called `redirect_uri`.

Example:
`https://facebook.com/oauth/authorize?client_id=123&redirect_uri=https://gamingforum.com/callback`

**The Flaw:**
Facebook is supposed to strictly validate that the `redirect_uri` is a safe, registered URL belonging to the gaming forum. If Facebook's validation is lazy, a hacker can change it.

**The Exploit (Stealing the Code):**
1. The hacker crafts a malicious link:
   `https://facebook.com/oauth/authorize?client_id=123&redirect_uri=https://evil-hacker.com/steal`
2. The hacker tricks a victim into clicking it.
3. The victim is taken to Facebook. Because `client_id=123` belongs to the gaming forum, Facebook asks: "Allow the gaming forum to access your account?"
4. The victim trusts the gaming forum, so they click "Yes."
5. Because of the manipulated `redirect_uri`, Facebook redirects the victim to the hacker's website instead of the forum:
   `https://evil-hacker.com/steal?code=SECRET_CODE_HERE`
6. The hacker reads their server logs, steals the `SECRET_CODE`, trades it for an Access Token, and completely takes over the victim's account on the gaming forum.

**Where to Look (Golden Points):**
*   **Tamper with the URI:** Whenever you see `redirect_uri=` in a URL, change it to your own domain. If the OAuth provider doesn't throw a "Mismatch Error" and actually redirects to your site, you have found a critical vulnerability.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
