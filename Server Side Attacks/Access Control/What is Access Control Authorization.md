# What is Access Control (Authorization)?

Imagine a large office building. **Authentication** is checking your ID at the front desk to prove who you are. **Access Control (Authorization)** is what determines which doors your keycard can actually open.

In a web application, access control is the invisible rulebook that decides if you are allowed to view a specific page, edit a post, or delete a user. 

It ensures that standard users can only see their own private data, managers can see their team's data, and administrators can see and manage everything. 

When these rules are broken or poorly implemented, hackers can access data they shouldn't, leading to massive data breaches or complete site takeovers.

**Where to Look (Golden Points):**
*   **The URL:** Look at URLs like `/user/profile` vs `/admin/dashboard`. Try navigating to restricted areas directly.
*   **Hidden Buttons:** Sometimes developers hide "Delete" buttons from normal users using CSS, but forget to block the actual action on the server. If you can find the API endpoint, you can often bypass the UI entirely.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
