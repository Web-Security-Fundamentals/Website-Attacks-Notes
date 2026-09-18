# JWT Abuse in APIs

Since modern APIs are "stateless," they almost exclusively rely on JSON Web Tokens (JWTs) for authentication instead of old-school session cookies.

Because JWTs are complex cryptographic objects, developers frequently configure them incorrectly, leading to massive API takeovers.

**Common API JWT Vulnerabilities:**
1.  **No Signature Verification:** The API reads the payload of the JWT to see who the user is, but forgets to actually run the cryptographic check to see if the signature is valid. A hacker can just decode the token, change their User ID, and the API trusts it blindly.
2.  **Weak Secret Keys:** If the API uses a weak secret key (like `api_secret_123`) to sign the tokens, a hacker can crack the key offline and forge valid admin tokens.
3.  **Token Leakage:** Mobile apps or SPAs often accidentally log JWTs into their crash reports, analytics tools (like Google Analytics), or the browser's URL history. Once leaked, anyone who finds the token can act as that user.

**Where to Look (Golden Points):**
*   **Always Tamper:** If you see an `Authorization: Bearer <token>` header, always try manipulating the token. Change the payload, remove the signature, or change the algorithm to "none". If the API still accepts it, you have found a critical flaw.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
