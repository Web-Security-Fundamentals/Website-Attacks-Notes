# The Purpose of the Host Header

In the early days of the internet, every single website had its own dedicated server and its own unique IP address. When you typed `bank.com`, your browser connected to `192.168.1.5` and the server knew exactly which website to show you because it only hosted one.

Today, servers are incredibly powerful. A single physical server (with one IP address) might host 5,000 different websites at the same time (Virtual Hosting).

If you connect to that single IP address and say "Give me the homepage," the server is confused. It asks, "Which homepage? I have 5,000 of them."

**The Solution:**
The HTTP `Host` header was invented to solve this. When your browser connects to the server's IP, it must include a mandatory header:
`Host: my-personal-blog.com`

The server reads this header, checks its internal routing table, and serves you the correct website out of the 5,000 it manages.

**Where to Look (Golden Points):**
*   **The Foundation:** Host header attacks happen because developers forget that this header is provided by the *user's browser*. Developers often mistakenly trust the Host header as an absolute truth, using it to generate links, send emails, or enforce security rules. If you can tamper with it, you can break the application's logic.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
