# CORS for Internal Network Scanning

CORS vulnerabilities are usually used to steal data from a specific API. However, if a website allows wildcard CORS (`*`) or blindly reflects origins, it can be abused to turn the victim's web browser into a scanning tool to attack the victim's own internal network.

**The Scenario:**
Many developers build internal tools (like an HR portal or a router configuration page) that only work if you are on the company's internal Wi-Fi or VPN (e.g., `http://intranet.local`). Because these tools are hidden behind the firewall, developers often put zero security on them, including leaving CORS wide open (`Access-Control-Allow-Origin: *`).

**The Exploit (Intranet Hijacking):**
1.  A company employee is sitting in the office, connected to the internal network.
2.  They browse the public internet and visit a hacker's website.
3.  The hacker's website contains JavaScript that tries to fetch data from `http://intranet.local` or `http://192.168.1.1`.
4.  Because the employee's browser is inside the network, it can reach those internal IPs.
5.  The browser sends the request. The internal router/intranet server has no security, so it responds with the data and an open CORS header.
6.  The browser allows the hacker's JavaScript to read the response, and the script sends the internal company secrets back to the hacker on the public internet.

**Where to Look (Golden Points):**
*   **Blind XSS / Water-holing:** This technique is often used when a hacker compromises a public blog that company employees frequently visit. They inject CORS-scanning scripts to map out the internal networks of the people visiting the site.

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
