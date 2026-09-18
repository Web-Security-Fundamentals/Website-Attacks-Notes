# Trusting OAuth Email Addresses (Account Takeover)

This is one of the most common logic flaws when implementing "Log in with [Provider]".

**The Scenario:**
A user registers for a website normally using the email `victim@email.com` and a password. 
Later, the website adds a "Log in with Google" button. The developer writes code that says: "When someone logs in with Google, check what email Google sends us. If that email already exists in our database, just log them into that account."

**The Flaw:**
Not all OAuth providers verify email addresses. For example, if you set up a custom OAuth provider or use a poorly configured identity service, you might be able to register an account on *that* service using `victim@email.com` without ever having to click a verification link in an email.

**The Exploit:**
1. The hacker realizes the target website trusts a specific, less-secure OAuth provider (let's call it "Provider X").
2. The hacker goes to "Provider X" and creates a new account, claiming their email is `victim@email.com`. The hacker doesn't need to verify it.
3. The hacker goes to the target website and clicks "Log in with Provider X".
4. Provider X tells the target website: "This user's email is `victim@email.com`."
5. The target website blindly trusts it, matches it to the victim's real account, and logs the hacker in as the victim.

**Where to Look (Golden Points):**
*   **Email Verification Status:** When you inspect the JSON data returned by an OAuth provider (like Google or Apple), there is almost always a field called `email_verified: true/false`. If the target website's developers fail to check this boolean field and only check the `email` string, the application is highly vulnerable to account takeover.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
