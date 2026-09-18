# JWT Signatures: Generation and Verification

The entire security of a JWT relies on the mathematical signature at the end of the token. Understanding how it works is key to hacking it.

**Generating the Signature:**
When you log in, the server builds your token. To create the final signature, it uses a cryptographic algorithm (defined in the header, usually `HS256`).

The server takes:
1. The encoded Header
2. The encoded Payload
3. A **Secret Key** (a long, complex password that lives safely on the server).

It mashes these three things together using the algorithm to generate a unique string of characters. This is the signature. It attaches this signature to the end of your token and gives it to you.

**Verifying the Signature:**
When you make a request (like "Delete Profile"), you send the token back to the server.
The server doesn't just trust the token. It rips off the signature you provided. 
It then looks at the Header and Payload, grabs its own Secret Key, and recalculates the math. 
*   If the signature the server just calculated matches the signature on your token, it knows the token is authentic and hasn't been tampered with.
*   If a hacker changed the payload from `"role": "user"` to `"role": "admin"`, the math will produce a completely different signature. The signatures won't match, and the server rejects it.

**Where to Look (Golden Points):**
*   **The Secret Key is Everything:** If a hacker can figure out the server's Secret Key, they can generate perfectly valid signatures themselves. They can forge a token saying they are the supreme administrator, sign it with the stolen key, and the server will accept it.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
