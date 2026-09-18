# Host Header Bypasses for CORS

Sometimes developers implement a CORS check that is logically flawed because they check the wrong HTTP header.

Instead of checking the `Origin` header (which the browser strictly controls and hackers cannot easily spoof), the developer writes code that checks the `Host` header to determine if the request is allowed.

**The Flawed Logic:**
The server code says: "If the `Host` header is `api.bank.com`, then assume this request is safe and reflect whatever is in the `Origin` header to allow it."

**The Exploit:**
1.  The hacker intercepts their request to the API.
2.  They leave the `Origin` header as `https://evil.com`.
3.  They look at the `Host` header. It says `Host: api.bank.com`.
4.  They tamper with it. Sometimes servers can be tricked if you provide *two* Host headers, or if you append data: `Host: api.bank.com.evil.com`. 

If the server relies on a spoofable header (like Host, X-Forwarded-Host, or X-Original-URL) to validate the CORS policy, a hacker can manipulate those headers to trick the server into outputting a permissive `Access-Control-Allow-Origin` header for their malicious domain.

**Where to Look (Golden Points):**
*   **Header Manipulation:** When testing CORS, don't just change the `Origin`. Try injecting `X-Forwarded-Host: target.com` or tampering with the `Host` header. If the CORS response changes based on these headers, the validation logic is fundamentally broken.

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
