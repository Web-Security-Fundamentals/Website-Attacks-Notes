# Mass Assignment Vulnerabilities

Mass Assignment (also called Auto-Binding) is a flaw that occurs when an API is too helpful.

Modern programming frameworks (like Ruby on Rails, Spring, or Laravel) try to save developers time. If a user submits a massive form with 20 fields (Name, Email, Age, Address, etc.), the framework automatically maps all those inputs directly into the database without the developer having to write 20 lines of code.

**The Flaw:**
A hacker intercepts the normal request for updating their profile:
`PUT /api/users/123`
`{"name": "John", "email": "john@test.com"}`

The hacker guesses (or finds in the documentation) that the database table probably has a field for user permissions, like `is_admin`. They simply add it to the JSON request:
`{"name": "John", "email": "john@test.com", "is_admin": true}`

If the developer used the "Mass Assignment" feature blindly, the framework will grab *everything* the hacker sent, including the `is_admin` field, and forcefully update the database. The hacker just promoted themselves to administrator.

**Where to Look (Golden Points):**
*   **Profile Updates and Registrations:** Anytime you are submitting JSON to update an object, try adding standard privileged fields like `"role": "admin"`, `"permissions": 99`, `"is_verified": true`, or `"wallet_balance": 9999`.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
