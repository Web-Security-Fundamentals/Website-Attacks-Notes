# Privilege Escalation

Privilege escalation is when a hacker starts as a normal user and tricks the application into treating them like an administrator or a higher-tier user.

This usually happens because the website trusts the user too much.

**Common Scenarios:**
1.  **Trusting the Browser:** The website might store your role in a cookie, like `Cookie: role=user`. If a hacker intercepts this and changes it to `role=admin`, a poorly designed server will just believe them.
2.  **Parameter Tampering:** When you update your profile, your browser sends `{"username":"john", "email":"john@email.com"}`. A hacker might add an extra line: `{"username":"john", "is_admin": true}`. If the server isn't filtering inputs, it will accidentally upgrade the account.
3.  **Unprotected Endpoints:** The developer might assume no one will ever find the secret URL `/api/v1/delete_everything`, so they don't bother putting a permission check on it.

**Where to Look (Golden Points):**
*   **Registration and Profile Updates:** Always intercept the requests when creating or updating an account. Try adding parameters like `role`, `admin`, `permissions`, or `group_id` to see if the server accepts them.
*   **Forced Browsing:** Use directory brute-forcing tools (like Gobuster) to find hidden admin panels. Just because there's no link to it doesn't mean it's protected.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
