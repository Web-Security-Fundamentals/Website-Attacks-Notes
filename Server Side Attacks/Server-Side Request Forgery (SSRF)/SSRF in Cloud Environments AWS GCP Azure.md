# SSRF in Cloud Environments (AWS, GCP, Azure)

SSRF is incredibly dangerous for websites hosted in the cloud (like Amazon Web Services).

Cloud providers have a secret, internal service running on every virtual machine called the Metadata Service. It lives at a specific, magic IP address: `169.254.169.254`. It contains sensitive information about the server, including its security credentials.

Normally, only the server itself can access this IP. But with SSRF, a hacker can trick the server into asking for it.

The hacker injects:
`http://169.254.169.254/latest/meta-data/iam/security-credentials/`

The vulnerable server fetches this URL, grabs its own secret AWS access keys, and hands them to the hacker. The hacker can now log into the company's AWS account, steal databases, or delete the entire infrastructure.

**Where to Look (Golden Points):**
*   **Cloud Targets:** Always test for the metadata IP `169.254.169.254` when you find an SSRF. 
*   **PDF Generators:** If a site converts HTML to PDF (like generating an invoice), try injecting an invisible `<iframe>` pointing to the metadata IP. The PDF generator will fetch the keys and print them right onto your invoice!

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
