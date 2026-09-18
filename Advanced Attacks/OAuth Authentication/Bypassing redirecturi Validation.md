# Bypassing redirect_uri Validation

When developers realize they need to validate the `redirect_uri`, they often write flawed validation logic (similar to CORS whitelists) that hackers can easily bypass.

**Common Bypasses:**

1.  **The Open Redirect Chain:**
    If the `redirect_uri` absolutely must start with `https://gamingforum.com`, the hacker looks for an Open Redirect vulnerability anywhere on the gaming forum (e.g., `https://gamingforum.com/out?url=https://evil.com`).
    They set the OAuth parameter to:
    `redirect_uri=https://gamingforum.com/out?url=https://evil.com`
    Facebook sees it starts with the correct domain, approves it, and sends the code to the open redirect, which forwards it to the hacker.

2.  **Directory Traversal:**
    `redirect_uri=https://gamingforum.com/callback/../../evil-path`
    Some servers normalize this, tricking the validation logic.

3.  **Flawed Regex (Subdomains):**
    If the validation allows any subdomain (e.g., `*.gamingforum.com`), the hacker might try to register a malicious subdomain if the company uses cloud services (like AWS S3 buckets or Azure apps) or use a dangling DNS record.

4.  **Parameter Pollution:**
    Sending the parameter twice:
    `?redirect_uri=https://gamingforum.com&redirect_uri=https://evil.com`
    The validation might check the first one, but the server uses the second one.

**Where to Look (Golden Points):**
*   **Fuzzing the URI:** Don't just try a completely different domain. Try appending your domain, using `@` symbols (`https://gamingforum.com@evil.com`), or finding open redirects on the target domain to bypass strict URL matching rules.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
