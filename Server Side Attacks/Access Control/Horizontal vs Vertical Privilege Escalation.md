# Horizontal vs. Vertical Privilege Escalation

When hacking access controls, we categorize the attack based on which direction you move in the hierarchy.

**Horizontal Privilege Escalation (Moving Sideways)**
You stay at the same privilege level, but you access data belonging to someone else. 
*   *Example:* You are a standard user. You use an IDOR vulnerability to read the private messages of another standard user. You haven't gained admin powers; you've just stepped into someone else's lane.

**Vertical Privilege Escalation (Moving Upwards)**
You jump from a low privilege level to a higher one.
*   *Example:* You are an unauthenticated guest, but you manage to access a dashboard meant for registered users. Or, you are a standard user, and you find a flaw that lets you delete users, a power reserved only for Administrators. 

**Where to Look (Golden Points):**
*   **Horizontal:** Focus on features that deal with personal data (messages, receipts, carts, private photos).
*   **Vertical:** Focus on features that manage the site itself (user management, site settings, global reports, deleting content).

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
