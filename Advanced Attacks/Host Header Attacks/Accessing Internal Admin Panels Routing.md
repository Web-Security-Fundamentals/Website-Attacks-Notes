# Accessing Internal Admin Panels (Routing Bypasses)

Many companies host both their public website and their private employee admin panel on the exact same physical server to save money.

They differentiate them using Virtual Hosting (the Host header):
*   If `Host: www.company.com` -> Show the public website.
*   If `Host: intranet.company.internal` -> Show the secret admin panel.

To secure the admin panel, the company configures their external firewall to block anyone on the internet from requesting `intranet.company.internal`.

**The Exploit:**
The hacker accesses the public website, bypassing the firewall because the request is allowed:
`GET /admin-dashboard HTTP/1.1`
`Host: www.company.com`
The server responds: "404 Not Found" (Because the dashboard isn't on the public site).

Now, the hacker changes the Host header:
`GET /admin-dashboard HTTP/1.1`
`Host: intranet.company.internal`

Sometimes, the firewall is lazy and only checks the IP address, letting the request through to the server. The web server reads the Host header, sees `intranet`, routes the hacker's request to the secret internal application, and suddenly the hacker is looking at the employee login screen.

**Where to Look (Golden Points):**
*   **Subdomain Bruteforcing:** If you find a list of subdomains (like `dev.target.com`, `staging.target.com`, `admin.target.com`) but they all timeout or give connection errors, try accessing the main public website (`www.target.com`) and setting the Host header to those hidden subdomains. You can often bypass external firewalls this way.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
