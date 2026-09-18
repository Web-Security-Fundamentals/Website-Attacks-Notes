# What is OAuth?

OAuth (specifically OAuth 2.0) is the technology behind the "Log in with Google" or "Log in with Facebook" buttons you see everywhere on the internet.

**The Problem it Solves:**
Before OAuth, if a new website (like a gaming forum) wanted to find your friends, it would literally ask you: "Please type in your Facebook username and password here." Giving your master password to a random gaming forum is a terrible idea.

**The OAuth Solution:**
OAuth allows the gaming forum (the "Client Application") to access your Facebook data (the "Resource Server") *without* ever seeing your password.

**How it works (The Flow):**
1. You click "Log in with Facebook" on the gaming forum.
2. The forum redirects your browser to `facebook.com`.
3. Facebook asks you: "Do you want to allow this gaming forum to see your public profile and email?"
4. You click "Yes."
5. Facebook generates a temporary, secret password called an **Authorization Code** and redirects your browser back to the gaming forum, attaching the code to the URL (`gamingforum.com/callback?code=123XYZ`).
6. The gaming forum's backend server takes that code and trades it directly with Facebook's backend server for an **Access Token**.
7. The gaming forum uses that Access Token to fetch your profile data and log you in.

**Where to Look (Golden Points):**
*   **The Redirects:** Hacking OAuth is entirely about intercepting, manipulating, or breaking the redirects between the Client Application and the OAuth Provider (Google/Facebook). Always trace the flow in Burp Suite using the Proxy History.

<br>

# Prevention / Mitigation
*   **Strict Redirect URI Validation:** The OAuth server must strictly validate the `redirect_uri` against an exact, hardcoded whitelist. Do not allow pattern matching or arbitrary subdomains.
*   **Use the 'state' Parameter:** Always implement a strong, unpredictable `state` parameter to tie the OAuth request to the user's current session, preventing CSRF-style account linking attacks.
*   **Validate the Token:** When receiving an access token, always query the provider's API to ensure the token actually belongs to your application's `client_id`, not an attacker's.
