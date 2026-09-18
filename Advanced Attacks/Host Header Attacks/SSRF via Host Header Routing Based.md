# SSRF via Host Header (Routing Based)

Server-Side Request Forgery (SSRF) happens when you trick a server into making a web request on your behalf. While usually done through URL parameters, the Host header is a prime vector in complex cloud environments.

**The Cloud Architecture Flaw:**
In modern cloud setups (like AWS), you don't connect directly to a web server. You connect to a massive Reverse Proxy (a traffic cop).
The traffic cop reads your Host header, figures out which internal server handles that website, and forwards your entire HTTP request to that internal IP address.

**The Exploit:**
1. The hacker connects to the public Reverse Proxy.
2. They change the Host header to a private, internal IP address (like the AWS Metadata server, which holds cloud passwords).
   `Host: 169.254.169.254`
3. If the Reverse Proxy is misconfigured (a "default" catch-all route), it doesn't know what website `169.254.169.254` belongs to. Instead of throwing an error, it might say, "Well, I guess I'll just forward the request to the IP address the user provided in the Host header."
4. The proxy routes the hacker's request into the highly secure internal network, fetches the cloud passwords, and returns them to the hacker.

**Where to Look (Golden Points):**
*   **The Internal IP Hunt:** Change the Host header to `localhost`, `127.0.0.1`, `192.168.0.1`, `10.0.0.1`, or `169.254.169.254`. If the server hangs for a long time, returns a completely different application, or returns cloud metadata, you have found a critical routing SSRF.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
