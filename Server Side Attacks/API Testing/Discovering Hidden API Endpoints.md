# Discovering Hidden API Endpoints

Developers often build APIs with dozens of endpoints (URLs that do specific things). While the main website might only use 5 of them, the other 45 might be hidden, undocumented, or meant only for internal use.

Because these hidden endpoints aren't meant for the public, they are often incredibly insecure. Finding them is half the battle in API hacking.

**How Hackers Find Them:**
1.  **Fuzzing (Brute-Forcing):** Using tools like Ffuf or Gobuster, a hacker takes a massive dictionary of common API words (like `/api/v1/users`, `/api/v2/admin`, `/api/dev/debug`) and throws them at the server to see which ones return a "200 OK" instead of a "404 Not Found".
2.  **API Documentation:** Developers love automated documentation tools like Swagger or OpenAPI. Often, they accidentally leave the documentation file publicly accessible (e.g., `site.com/api/swagger.json` or `site.com/v1/openapi.yaml`). This file literally lists every single secret endpoint on the entire server.
3.  **JavaScript Analysis:** Hackers will comb through the massive JavaScript files that run the frontend website. Developers frequently hardcode all the API URLs they *might* need right into the JavaScript, even if the user never clicks a button to trigger them.

**Where to Look (Golden Points):**
*   **Version Control:** If you see an API call going to `/api/v3/profile`, immediately try `/api/v1/profile` and `/api/v2/profile`. Older versions of the API are almost always left running, and they are usually full of patched vulnerabilities that the developers forgot to turn off.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
