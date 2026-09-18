# Failing to Verify the Signature

This sounds unbelievable, but it is a surprisingly common vulnerability: the developer correctly generates the token and signs it, but forgets to write the code that actually *verifies* the signature when the token comes back.

**How it happens:**
When a server receives a JWT, the developer is supposed to use a function like `jwt.verify(token, secret_key)`. This checks the math and returns the data.

However, many JWT libraries also offer a function called `jwt.decode(token)`. This function just un-encodes the Base64 data so you can read it, but it explicitly **does not check the signature**.

If a developer mistakenly uses `decode` instead of `verify` when checking permissions, the application is completely broken.

**The Exploit:**
1. The hacker copies their token.
2. They Base64 decode the payload, change their user ID to the Admin's user ID, and Base64 encode it back.
3. They leave the original signature alone (even though it's now mathematically invalid).
4. They send the token to the server.
5. The server uses `decode`, reads the fake Admin ID, skips the signature check entirely, and grants access.

**Where to Look (Golden Points):**
*   **The Mismatch Test:** The easiest way to test for this is to simply change one character in the payload of your token. Send it to the server. If the server accepts it, they are not verifying signatures at all, and you have full run of the application.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
