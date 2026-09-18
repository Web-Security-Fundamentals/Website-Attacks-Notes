# Session Tokens and Access Control

Because the internet (HTTP) is inherently forgetful, every time you click a link, the server forgets who you are. 

To fix this, the server gives you a Session Token (usually a cookie) when you log in. This token is your digital identity card. Every time your browser makes a request, it flashes this card at the server.

Access control relies **entirely** on this token.

When you try to delete a file, the server:
1. Looks at your session token.
2. Looks up who the token belongs to in the database (e.g., "This is User #5").
3. Checks if User #5 has permission to delete files.

If the token system is broken, the access control system breaks with it. If a hacker can guess your token, steal it, or forge a fake one, the server will blindly believe the hacker is you, and grant them all your permissions.

**Where to Look (Golden Points):**
*   **Token Predictability:** Look at your session cookie. Is it a long, random string of gibberish? Good. Is it something simple like `session_id=123`? Bad. Try changing it to `124` to instantly take over the next user's account.
*   **JWT Decoding:** If the token is a JWT (JSON Web Token), decode it. Sometimes developers mistakenly put access control flags (like `"admin": false`) directly inside the token. If the signature isn't verified properly, you can change it to `true`.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
