# Testing for Access Control Vulnerabilities

Testing for these flaws is mostly manual work. Automated scanners are terrible at finding them because a scanner doesn't understand the difference between "my data" and "your data."

To test effectively, you need a setup with different accounts:
1.  **Account A:** An Administrator
2.  **Account B:** A regular User
3.  **Account C:** Another regular User

**The Process:**
1.  **Map the Site:** Log in as the Admin and click every button. Capture all the requests in a proxy (like Burp Suite).
2.  **Test Vertical:** Take an Admin-only request (like deleting a post). Swap the Admin's session cookie with User B's session cookie, and send it again. If the post deletes, you have vertical escalation.
3.  **Test Horizontal:** Log in as User B. View your own private data (like `receipt_id=10`). Swap the ID to User C's receipt (`receipt_id=11`). If you see User C's data, you have horizontal escalation (IDOR).

**Where to Look (Golden Points):**
*   **Multi-Tenant SaaS Apps:** Applications where different companies share the same platform are goldmines for access control flaws. Try to access data belonging to a completely different company (tenant) on the same platform.
*   **Burp Suite Extensions:** Use extensions like "Authorize" or "AuthMatrix" to automate the tedious process of swapping cookies and replaying requests.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
