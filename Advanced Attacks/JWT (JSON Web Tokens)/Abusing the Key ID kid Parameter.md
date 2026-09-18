# Abusing the Key ID (kid) Parameter

In complex enterprise systems, a server might use multiple different secret keys to sign JWTs (for example, rotating keys every month for security).

To help the server know *which* key to use to verify a specific token, the JWT standard allows an optional parameter in the Header called `kid` (Key ID). 

The header might look like: `{"alg": "HS256", "kid": "key_version_2"}`.
When the server sees this, it looks in its own database or file system for a key named `key_version_2` and uses it to verify the signature.

**The Exploit (Directory Traversal):**
If the server is poorly coded, it might use the `kid` value directly to search its file system for the key file. A hacker can abuse this using Path Traversal.

The hacker changes the header to: `{"alg": "HS256", "kid": "../../../../../dev/null"}`.
The server follows the path and uses the `/dev/null` file (an empty file in Linux) as the secret key. 

Since the hacker knows the secret key is now completely empty (blank), they can easily forge a new token with admin privileges and sign it using a blank secret key. The server verifies it against the empty `/dev/null` file, the math matches, and the hacker gets in.

**Where to Look (Golden Points):**
*   **Header Inspection:** If you see a `kid` parameter in the JWT header, try manipulating it. Try path traversal (`../../../etc/passwd`), SQL injection (`key1' OR 1=1`), or command injection, depending on how you think the server is looking up the keys.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
