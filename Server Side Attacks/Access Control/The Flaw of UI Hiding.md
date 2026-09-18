# The Flaw of UI Hiding

A classic mistake developers make is enforcing security by just hiding things on the screen. 

They write code that says: "If the user is not an admin, hide the 'Delete User' button." 

To a normal user, the site looks secure because the button isn't there. But hackers don't use websites normally. They use proxy tools (like Burp Suite) to look at the raw HTTP traffic behind the scenes.

The hacker knows (or guesses) that clicking the button sends a request to `/api/delete_user`. They don't need the button; they just manually type out the request and send it to the server. 

If the server relies entirely on the UI being hidden and doesn't explicitly check the hacker's permissions when the request arrives, the hacker successfully deletes the user.

**Where to Look (Golden Points):**
*   **JavaScript Files:** Comb through the website's frontend JavaScript files. You will often find references to hidden administrative API endpoints that the UI is trying to hide from you.
*   **Role Swapping:** Log in as an admin, capture an admin request (like adding a user), then log out. Log in as a regular user and replay that exact same request. If it works, you've proved UI hiding is their only defense.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
