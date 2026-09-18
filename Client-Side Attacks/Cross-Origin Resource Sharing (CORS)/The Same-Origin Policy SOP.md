# The Same-Origin Policy (SOP)

To understand CORS, you first have to understand the fundamental law of web security: the Same-Origin Policy (SOP).

Imagine the internet without SOP. You log into your bank. In another tab, you open a malicious hacker's blog. The hacker's blog contains JavaScript that secretly says: "Reach out to the bank tab, read the account balance, and send it back to me." Without SOP, that JavaScript would execute perfectly, and the internet would be completely unusable.

**The Rule:**
The Same-Origin Policy is a strict rule built into every web browser. It states: **JavaScript running on one website (Origin A) is absolutely forbidden from reading data from another website (Origin B).**

An "Origin" is the combination of three things:
1.  **Protocol** (e.g., `https://`)
2.  **Domain** (e.g., `bank.com`)
3.  **Port** (e.g., `:443`)

If *any* of those three things are different, they are different origins. `https://api.bank.com` and `https://www.bank.com` are different origins. 

Under SOP, if `evil.com` tries to read data from `bank.com`, your web browser acts as a bouncer, blocks the request, and throws an error in the console.

**Where to Look (Golden Points):**
*   **It's a Browser Feature:** SOP is enforced by the victim's browser, not the server. Hackers don't care about SOP when attacking servers directly (using tools like curl or Burp). SOP only matters when a hacker is trying to force a *victim's browser* to do the dirty work.

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
