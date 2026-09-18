# Best Practices for Robust Access Control

Access control flaws usually happen because developers try to sprinkle permission checks randomly throughout their code, inevitably forgetting one. Secure access control requires a solid foundation.

1.  **Deny by Default:** The default stance of any application should be "No." Developers should have to explicitly write code to grant access to a page, rather than explicitly writing code to protect it. If a developer forgets a check, the page remains secure.
2.  **Centralize Logic:** Don't put permission checks in every single UI button or API route. Use centralized middleware or policies. This means if you need to update how "Admin" privileges work, you only change it in one place.
3.  **Check on the Server, Never the Client:** Never trust the browser. Every single server-side action must re-verify the user's permissions, regardless of what the UI looks like.
4.  **Use Ownership Checks:** When looking up data by an ID, always include the user in the database query. Instead of `SELECT * FROM data WHERE id = 5`, use `SELECT * FROM data WHERE id = 5 AND owner_id = CURRENT_USER`. This completely eliminates IDOR.

**Where to Look (Golden Points):**
*   **As a Tester:** Look for inconsistencies. If an application requires a password to change your email, but doesn't require a password to change your phone number, their access control logic is decentralized and likely flawed. Poke at the weaker endpoints.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
