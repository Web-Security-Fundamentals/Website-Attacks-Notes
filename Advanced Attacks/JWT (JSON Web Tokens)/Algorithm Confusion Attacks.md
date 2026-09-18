# Algorithm Confusion Attacks

This is an advanced, highly clever attack that exploits how some JWT libraries handle public/private key cryptography.

There are two main ways to sign a JWT:
*   **HS256 (Symmetric):** Uses one Secret Key to both sign and verify.
*   **RS256 (Asymmetric):** Uses a Private Key to sign, and a Public Key to verify. The Public Key is often freely available for anyone to download.

**The Vulnerability:**
Some flawed JWT libraries have a generic `verify(token, key)` function. The library looks at the `alg` header in the token to decide whether to treat the `key` as an HMAC secret or an RSA public key.

**The Exploit:**
1. The target website uses `RS256`. The server signs tokens securely with a hidden Private Key.
2. The server verifies tokens using a Public Key. Because it's public, the hacker downloads a copy of it.
3. The hacker alters their JWT payload to gain admin rights.
4. The hacker changes the header from `"alg": "RS256"` to `"alg": "HS256"`.
5. The hacker signs their forged token using the *Public Key* as if it were a symmetric *Secret Key*.
6. The hacker sends the token.

**The Server's Mistake:**
The server reads the header, sees `HS256`. It takes its own Public Key and, because of the library flaw, uses it as an `HS256` symmetric secret to verify the math. Because the hacker used the exact same Public Key to sign it, the math perfectly matches! The hacker bypasses the cryptography entirely.

**Where to Look (Golden Points):**
*   **RS256 Tokens:** If you see `"alg": "RS256"`, try to find the site's public key (often hosted at a `/jwks.json` endpoint). Once you have it, attempt the algorithm confusion attack by swapping it to `HS256`.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
