# API-Based Server-Side Request Forgery (SSRF)

APIs don't just talk to users; they frequently talk to *other* servers. An API might reach out to a payment gateway, a cloud storage bucket, or a partner company's database.

SSRF occurs when a hacker can trick the API into reaching out to a server of the hacker's choosing, rather than the intended destination.

**The Flaw:**
Imagine an API that translates websites. You give it a URL, it fetches the site, and translates it.
`POST /api/translate`
`{"url": "https://french-news.com"}`

**The Exploit:**
The hacker changes the JSON payload:
`{"url": "http://169.254.169.254/latest/meta-data/"}` (This is the secret internal IP address for AWS cloud servers).

The API, blindly following orders, fetches that internal URL. Because the API server is inside the company's network, it is allowed to access that secret IP. The internal server replies with the company's master AWS passwords, and the API kindly returns them to the hacker in the translation box.

The hacker used the API as a proxy to attack the company's internal network from the inside.

**Where to Look (Golden Points):**
*   **Webhooks and Callbacks:** If an API asks you to provide a "Webhook URL" to notify you when a job is done, that is a prime target for SSRF.
*   **Image/File Fetching:** Any API endpoint that asks for a URL to download a profile picture or import data. Try pointing it to `http://localhost` or internal IPs like `http://10.0.0.1`.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
