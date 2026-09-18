# CSRF in OAuth (The 'state' Parameter)

A standard Cross-Site Request Forgery (CSRF) attack forces a victim to do an action they didn't intend to. In OAuth, this usually means forcing the victim to log into the *hacker's* account instead of their own.

**The Flaw:**
If the OAuth flow doesn't have CSRF protection, there is no way for the gaming forum to know if the user *actually* initiated the login process, or if a hacker is forcing them to.

**The Exploit (Account Binding):**
1. The hacker goes to the gaming forum and clicks "Link my Google Account".
2. Google redirects the hacker back with a code: `gamingforum.com/callback?code=HACKER_CODE`.
3. The hacker intercepts this URL *before* their browser sends it to the forum.
4. The hacker tricks the victim (who is already logged into the forum) into clicking that exact link.
5. The victim's browser sends `code=HACKER_CODE` to the forum.
6. The forum links the victim's forum profile to the *hacker's* Google account.
7. Later, the hacker clicks "Log in with Google" and is instantly logged into the victim's forum account!

**The Fix (The 'state' parameter):**
To prevent this, the forum must generate a random, unguessable `state` token when the user clicks "Log in," save it in a cookie, and send it to Google. Google must send it back: `gamingforum.com/callback?code=123&state=XYZ`. 
The forum checks if the `state` in the URL matches the `state` in the user's cookie. If they don't match, the login is rejected.

**Where to Look (Golden Points):**
*   **Missing State:** If the OAuth authorization URL does not contain a `state` parameter (or a `nonce`), or if you can simply delete the `state` parameter from the URL and the login still works, the application is highly vulnerable to CSRF account hijacking.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
