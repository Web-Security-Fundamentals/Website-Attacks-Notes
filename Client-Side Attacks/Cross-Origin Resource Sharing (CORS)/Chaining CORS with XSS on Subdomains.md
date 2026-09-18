# Chaining CORS with XSS on Subdomains

Sometimes, a developer implements CORS perfectly. They use a strict whitelist and only allow exact, trusted subdomains. 
For example, `api.bank.com` only allows `https://www.bank.com` and `https://support.bank.com`. It ignores everything else.

This looks secure, but it creates a massive attack surface. If *any* of those trusted subdomains get hacked, the API falls with it.

**The Exploit Chain:**
1.  **The Weak Link:** The hacker investigates the whitelisted subdomains. `www.bank.com` is highly secure. However, `support.bank.com` is running an outdated helpdesk software that is vulnerable to Cross-Site Scripting (XSS).
2.  **The Injection:** The hacker injects a malicious JavaScript payload into `support.bank.com` (e.g., by submitting a malicious support ticket).
3.  **The Heist:** When an admin views the ticket, the hacker's JavaScript executes. Because the JavaScript is running *on* `support.bank.com`, its Origin is `https://support.bank.com`.
4.  **The Bypass:** The malicious script reaches out to the highly secure `api.bank.com`. The API checks the Origin, sees it's on the trusted whitelist, and happily hands over the sensitive data to the hacker's script.

**Where to Look (Golden Points):**
*   **Map the Trust:** When you find an API, look at the ACAO headers it returns. Make a list of every subdomain it trusts. Your job is no longer to hack the API; your job is to find an XSS vulnerability on *any* of those trusted subdomains.

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
