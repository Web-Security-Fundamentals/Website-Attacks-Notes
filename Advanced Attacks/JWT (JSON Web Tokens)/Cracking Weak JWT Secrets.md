# Cracking Weak JWT Secrets

If a website uses the `HS256` algorithm, the security of the JWT relies entirely on a single "Secret Key" stored on the server.

If developers are lazy, they might use a weak, easily guessable secret key like `secret`, `password123`, `myapp`, or `123456`.

**The Attack (Offline Cracking):**
Because the hacker has the JWT, they have everything they need to crack the secret key on their own computer, without ever sending a request to the target website. This makes it impossible for the website to detect the attack.

1. The hacker uses a tool like Hashcat or John the Ripper.
2. They feed the tool the JWT and a massive dictionary of common passwords.
3. The tool rapidly guesses a password from the dictionary, does the `HS256` math with the JWT's header and payload, and checks if the resulting signature matches the signature on the JWT.
4. It can do this millions of times a second. If the secret key is weak, the tool will crack it in seconds.

**The Impact:**
Once the hacker knows the secret key, they have the "keys to the kingdom." They can forge their own tokens, give themselves any permissions they want, or impersonate any user on the platform. The server will accept these forged tokens as perfectly valid.

**Where to Look (Golden Points):**
*   **Always try cracking:** Whenever you find a JWT, run it through a cracking tool with a standard dictionary like `rockyou.txt`. You will be surprised how often developers use simple dictionary words as their cryptographic secrets.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
