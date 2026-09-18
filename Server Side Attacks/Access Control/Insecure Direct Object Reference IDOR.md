# Insecure Direct Object Reference (IDOR)

IDOR is one of the most common and damaging access control vulnerabilities on the internet.

It happens when a website uses numbers or IDs to look up information, but forgets to check if you actually own that information.

Imagine you log in to view your receipt. The URL is: `site.com/receipt?id=50`
The website sees you are logged in, looks up receipt 50, and shows it to you.

The IDOR vulnerability happens when you change the URL to: `site.com/receipt?id=51`.
If the website blindly trusts that you are allowed to see it and shows you someone else's receipt, you have found an IDOR.

**Where to Look (Golden Points):**
*   **Sequential Numbers:** Look for parameters in URLs, POST bodies, or JSON requests that use sequential numbers (`user_id=123`, `doc=405`).
*   **APIs and Mobile Apps:** Mobile apps are notorious for IDOR. They often request data via hidden APIs. Intercept the traffic and look for IDs being passed back and forth.
*   **UUIDs:** If a site uses long, random strings (UUIDs) instead of numbers, IDOR is harder because you can't guess the next number. But if you can find another user's UUID somewhere else on the site, you can still exploit it.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
