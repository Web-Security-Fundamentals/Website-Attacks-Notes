# The Danger of the 'null' Origin

In the rules of CORS, there is a special, edge-case origin called `null`. 

Browsers send `Origin: null` in a few specific situations, such as when a request is made from a local HTML file on your hard drive (e.g., `file:///C:/test.html`), or when a request is initiated from inside a sandboxed iframe.

**The Mistake:**
Some developers notice that their PDFs or local testing tools are getting blocked by CORS. To quickly fix it, they add the `null` origin to their whitelist, or they configure their server to automatically reflect `null` if it sees it.
`Access-Control-Allow-Origin: null`

**The Exploit:**
Hackers can weaponize this. A hacker can't easily force your browser to have the origin `bank.com`, but they *can* easily force your browser to have the `null` origin.

The hacker creates a malicious website and embeds an iframe with the `sandbox` attribute:
`<iframe sandbox="allow-scripts allow-top-navigation allow-forms" src="data:text/html,...malicious_script..."></iframe>`

Because the script runs inside a sandboxed iframe, the browser strips away the hacker's domain and assigns the script the `Origin: null`. 

The script reaches out to the target server. The server sees `null`, assumes it's safe (because of the developer's mistake), and replies with `Access-Control-Allow-Origin: null` and `Access-Control-Allow-Credentials: true`. The hacker steals the data.

**Where to Look (Golden Points):**
*   **The Null Test:** Always send a request with `Origin: null`. If the server reflects it back and allows credentials, it is highly vulnerable to sandboxed iframe attacks.

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
