# Authentication vs. Authorization

These two terms are constantly mixed up, but they mean very different things in hacking.

**Authentication = Identity (Who are you?)**
This is the login page. You provide a username and password. The system checks its database and says, "Yes, you are John Doe." It then gives you a session cookie so it remembers you. 
*   *Hacking Authentication:* Guessing passwords, stealing cookies, or bypassing 2FA.

**Authorization = Permissions (What are you allowed to do?)**
This happens *after* you log in. You click a button to view an invoice. The system asks, "Is John Doe allowed to view Invoice #500?" 
*   *Hacking Authorization:* You are logged in as John Doe, but you trick the system into letting you view Jane Doe's invoice, or trick the system into giving you Administrator privileges.

**Where to Look (Golden Points):**
*   Always test authorization as an authenticated user. Log in with a low-level account and see how far you can push the boundaries of what you are allowed to do.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
