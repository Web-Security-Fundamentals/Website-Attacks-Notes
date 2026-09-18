# JWT Expiration and Revocation Problems

Because JWTs are "stateless," they are incredibly difficult to revoke (cancel). 

With old-school session cookies, if a user clicks "Log Out" or gets banned, the server just deletes their session from its database. Their cookie instantly becomes useless.

With JWTs, the server doesn't keep a database. If the server issues a JWT that is valid for 30 days, that token is valid for 30 days. If the user clicks "Log Out" on day 2, their browser deletes the token, but the token itself *is still mathematically valid*. If a hacker stole that token on day 1, they can continue using it for 29 more days, and the server has no easy way to stop them.

**The Fixes (Best Practices):**
1.  **Short Expiration Times:** JWTs should have very short expiration times (the `exp` claim in the payload), like 15 minutes. 
2.  **Refresh Tokens:** To prevent the user from having to log in every 15 minutes, the server provides a long-lived "Refresh Token" that is stateful (stored in a database). When the 15-minute JWT expires, the browser uses the Refresh Token to ask for a new JWT. If the user is banned or logged out, the server revokes the Refresh Token, stopping the cycle.
3.  **Token Blocklists:** Some companies implement a database of "revoked" JWTs. This defeats the entire purpose of being "stateless," but is sometimes necessary for high-security applications to instantly kill a stolen token.

**Where to Look (Golden Points):**
*   **Expiration Check:** Decode the JWT and look at the `exp` (expiration) timestamp. Convert it to a human-readable date. Is it valid for a year? That's a massive security risk.
*   **The Logout Test:** Log in, copy your JWT, and then click "Log Out." Use a tool like Postman to send a request using your copied JWT. If the server still accepts it, their logout button is essentially fake.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
