# XXE to SSRF

XXE is most famous for stealing local files, but because the `SYSTEM` keyword allows you to specify a URL instead of a file path, XXE is also a guaranteed Server-Side Request Forgery (SSRF) vulnerability.

**The Exploit:**
Instead of asking the XML parser to read `/etc/passwd`, the hacker asks it to read an internal IP address or a cloud metadata server.

```xml
<!DOCTYPE foo [
  <!ENTITY ssrf SYSTEM "http://169.254.169.254/latest/meta-data/">
]>
<data>&ssrf;</data>
```

When the XML parser executes this, it acts exactly like a web browser. The backend server reaches out to `169.254.169.254`, downloads the cloud infrastructure passwords, and replaces the `&ssrf;` entity with those passwords.

**The Danger:**
Unlike traditional SSRF (which often relies on bypassing URL filters), XXE-based SSRF happens at the parser level. It bypasses almost all application-level routing filters because the application developer has no idea the XML parser is secretly making HTTP requests in the background.

**Where to Look (Golden Points):**
*   **Internal Port Scanning:** You can use XXE to scan the server's internal network. Inject `SYSTEM "http://localhost:22"` or `SYSTEM "http://localhost:8080"`. Based on how long the server takes to respond, or the specific error message it throws, you can map out exactly which ports are open on the internal firewall.

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
