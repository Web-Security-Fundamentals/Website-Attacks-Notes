# The Access-Control-Allow-Credentials Header

The `Access-Control-Allow-Origin` (ACAO) header isn't enough on its own to steal private data. 

For a hacker's website (`evil.com`) to steal your private banking details, it needs your browser to send your session cookies to the bank along with the request. Otherwise, the bank will just see an anonymous request and return an error.

By default, modern browsers refuse to send cookies in Cross-Origin requests.

**The Key to the Kingdom:**
To force the browser to send cookies, the server must explicitly give permission by sending a second, highly critical header:
`Access-Control-Allow-Credentials: true` (ACAC)

This header tells the browser: *"Yes, I am perfectly fine with you sending this user's sensitive session cookies along with this cross-origin request."*

**The Lethal Combination:**
For a CORS vulnerability to be exploitable for stealing private data or taking over accounts, a server must have **both** flaws simultaneously:
1. It must dynamically reflect any Origin (e.g., `evil.com`) in the ACAO header.
2. It must set `Access-Control-Allow-Credentials: true`.

If a hacker finds a site doing both of these things, they can steal any data from that API just by getting a victim to click a link.

**Where to Look (Golden Points):**
*   **The Duo:** When testing CORS by injecting a fake `Origin`, always look at the response. You need both the reflected ACAO header *and* the `ACAC: true` header for a high-impact exploit. If `ACAC` is missing, you can only exploit unauthenticated data.

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
