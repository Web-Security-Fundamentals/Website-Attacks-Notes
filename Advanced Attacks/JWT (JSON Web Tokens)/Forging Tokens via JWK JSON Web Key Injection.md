# Forging Tokens via JWK (JSON Web Key) Injection

When applications use asymmetric cryptography (like `RS256`), they often host a public file called a JWK Set (JSON Web Key Set). This is a file containing the public keys needed to verify tokens.

Sometimes, the JWT header contains a parameter called `jku` (JWK Set URL), which tells the server exactly where to go on the internet to download the public key needed to verify the token.
Header: `{"alg": "RS256", "jku": "https://trusted-site.com/keys.json"}`

**The Exploit:**
If the server blindly trusts the `jku` parameter, it's game over.

1. The hacker generates their own Private/Public key pair on their computer.
2. They host their Public Key on their own website: `https://evil.com/my-keys.json`.
3. The hacker forges a JWT with admin privileges and signs it with their own Private Key.
4. They change the JWT header to point to their website: `{"alg": "RS256", "jku": "https://evil.com/my-keys.json"}`.
5. They send the token to the victim server.

The server reads the token, sees the `jku` URL, and obediently visits `evil.com` to download the public key. It then uses the hacker's public key to verify the hacker's token. The signature matches perfectly, and the hacker is granted full access.

**Where to Look (Golden Points):**
*   **The `jku` and `x5u` headers:** If you see these headers pointing to URLs, try pointing them to a server you control. If the target server pings your server, you have a critical vulnerability (and also an SSRF vulnerability!).

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
