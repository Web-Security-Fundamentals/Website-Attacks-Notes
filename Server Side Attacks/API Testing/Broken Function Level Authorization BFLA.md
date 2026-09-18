# Broken Function Level Authorization (BFLA)

While BOLA is about accessing someone else's *data*, BFLA is about accessing *functions* or actions that you shouldn't be allowed to perform.

APIs have different levels of functions. Normal users can read data (`GET`), but only admins should be able to delete data (`DELETE`) or create new users (`POST`).

**The Flaw:**
The application interface hides the "Delete User" button from normal users. The developer assumes that because the button is invisible, no one can click it. They forget to tell the backend API server to actually reject the request if a normal user sends it.

**The Exploit:**
1.  **Method Tampering:** A normal user intercepts a normal request, like `GET /api/users/123`. They change the HTTP method to `DELETE /api/users/123`. If the API relies on the frontend to hide the button and doesn't check the user's role on the backend, the user is deleted.
2.  **Endpoint Guessing:** A normal user knows their profile URL is `site.com/api/profile`. They guess that an admin panel might exist at `site.com/api/admin/users`. They try to navigate there. If the backend doesn't explicitly check if they are an admin, it grants them access.

**Where to Look (Golden Points):**
*   **Administrative Endpoints:** Hunt for URLs containing `/admin/`, `/superuser/`, `/manage/`, or `/config/`. Even if you are a low-level user, try sending requests to them.
*   **HTTP Method Fuzzing:** If you find an API endpoint that only accepts `GET`, try sending an `OPTIONS`, `PUT`, `PATCH`, or `DELETE` request to the exact same URL to see if hidden administrative functions are exposed.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
