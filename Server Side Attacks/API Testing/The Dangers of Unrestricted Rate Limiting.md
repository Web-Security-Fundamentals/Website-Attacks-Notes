# The Dangers of Unrestricted Rate Limiting

APIs are designed to handle thousands of requests a second. If developers don't intentionally put a speed limit (Rate Limiting) on how fast a user can make requests, the API becomes a weapon.

Without rate limiting, hackers can abuse APIs for three main things:

**1. Denial of Service (DoS):**
A single hacker can write a script to send 50,000 requests per second to a heavy, database-intensive API endpoint (like a complex search feature). The server runs out of memory trying to answer them all and crashes, taking the whole website offline.

**2. Brute Forcing and Credential Stuffing:**
If the `/api/login` endpoint has no rate limit, a hacker can test 10 million stolen passwords against an account in a matter of minutes, practically guaranteeing they will hack the account.

**3. Data Scraping (Enumeration):**
If a hacker finds a BOLA vulnerability (where they can access user profiles by ID), a lack of rate limiting allows them to steal the entire company's database. They just run a script requesting IDs from 1 to 1,000,000 as fast as their internet connection allows.

**Where to Look (Golden Points):**
*   **Login and Password Reset:** These are the most critical places to test. If you can send 100 login requests in 5 seconds without getting an HTTP 429 "Too Many Requests" error, the API is vulnerable.
*   **Search Features:** Try sending massive, complex search queries repeatedly to see if you can slow the server down.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
