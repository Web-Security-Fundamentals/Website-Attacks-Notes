# JSON Web Tokens (JWT) Overview

A JSON Web Token (JWT) is a modern, widely used standard for proving your identity on the internet. Instead of the server keeping a database of who is logged in (stateful), it gives you a JWT. You show this token to the server with every request, and the server knows who you are.

A JWT is easy to spot. It's a long string of letters and numbers divided into three parts by dots (`.`):
`xxxxx.yyyyy.zzzzz`

**The Three Parts:**
1.  **Header (xxxxx):** This tells the server what type of token it is and what algorithm was used to secure it (usually HMAC SHA256 or RSA).
2.  **Payload (yyyyy):** This is the juicy part. It contains the actual data (claims) about the user, like `{"user_id": 123, "role": "admin"}`. 
3.  **Signature (zzzzz):** This is the security seal. The server takes the Header, the Payload, and a secret password only the server knows, and does some math to create this signature.

*Crucial Note:* The Header and Payload are just Base64 encoded, **not encrypted**. Anyone can decode them and read the data. The security relies entirely on the Signature. If a hacker alters the Payload, the Signature won't match, and the server will reject the token.

**Where to Look (Golden Points):**
*   **Local Storage / Headers:** Look in your browser's Developer Tools under Application -> Local Storage. JWTs are often saved here and sent to the server in the HTTP Header as `Authorization: Bearer <token>`.
*   **Decoding:** If you find a token with two dots in it, copy it and paste it into a site like `jwt.io` to instantly read the data inside the payload.

<br>

# Prevention / Mitigation
*   **Enforce the Algorithm:** Hardcode the expected signing algorithm (e.g., `RS256`) on the backend. Never trust the `alg` header provided inside the user's token.
*   **Protect the Secret Key:** If using HMAC (`HS256`), use a long, cryptographically random secret key. A weak key can be brute-forced offline in seconds.
*   **Implement Proper Expiration and Revocation:** Always set a short `exp` (expiration) time. Because JWTs are stateless, you must also maintain a server-side blacklist to immediately revoke stolen or logged-out tokens.
