# The Dangers of Sensitive Data in JWTs

A very common mistake beginners make is assuming that because a JWT is used for security, the data inside it is hidden or encrypted. 

**This is entirely false.**

The Header and Payload of a standard JWT are merely Base64 encoded. Base64 is not encryption; it's just a way of translating data into a format that is safe to send over the internet. Anyone with a web browser or a decoding tool can instantly translate it back into readable text.

**The Flaw:**
If a developer thinks the JWT is secret, they might put sensitive information inside the payload to save database lookups. 
For example:
`{"user_id": 10, "role": "user", "social_security_number": "123-456-7890", "password_hash": "abc123xyz"}`

**The Impact:**
If a hacker intercepts the JWT (via a man-in-the-middle attack over unsecured Wi-Fi) or steals it via an XSS vulnerability, they don't even need to crack the signature or bypass the access controls. They can simply decode the token and instantly read the victim's social security number and password hash in plain text.

**Where to Look (Golden Points):**
*   **Always Decode:** The very first thing you should do when you find a JWT is paste it into a decoder. Comb through the JSON payload looking for PII (Personally Identifiable Information), internal server IPs, password hashes, or API keys that the developer accidentally leaked.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
