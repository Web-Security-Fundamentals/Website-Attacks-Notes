# CORS Misconfigurations and Access Control

CORS (Cross-Origin Resource Sharing) is a browser feature that dictates whether one website is allowed to read data from another website. 

Normally, a hacker's website (`evil.com`) cannot read private data from your bank's API (`api.bank.com`) because the browser blocks it.

However, developers often misconfigure CORS, telling the browser, "It's okay, let *any* website read our data."

If a hacker finds this misconfiguration, they can bypass the bank's access controls. 
1. The hacker tricks you into visiting `evil.com`.
2. `evil.com` executes a script that asks `api.bank.com` for your account balance.
3. Because you are logged into your bank, your browser attaches your valid session cookies to the request.
4. The bank's access control sees your valid cookies, approves the request, and sends the balance back.
5. Because CORS is misconfigured, your browser allows `evil.com` to read the response and steal your data.

**Where to Look (Golden Points):**
*   **The Origin Header:** When testing an API, add the header `Origin: https://evil.com` to your request. If the server responds with `Access-Control-Allow-Origin: https://evil.com` AND `Access-Control-Allow-Credentials: true`, you have found a critical vulnerability allowing full access control bypass via a malicious site.

<br>

# Prevention / Mitigation
*   **Deny by Default:** The application should explicitly deny access to all resources by default. Access should only be granted if a specific rule explicitly allows the current user's role.
*   **Centralized Authorization Logic:** Do not scatter `if (user.isAdmin)` checks throughout the code. Use a centralized authorization framework or middleware to ensure policies are applied consistently across every single API endpoint.
*   **Avoid Direct Object References:** Stop using predictable database IDs (`/invoice/123`). Use unpredictable, universally unique identifiers (UUIDs) like `/invoice/a8f5c2b0...` to make it impossible for attackers to guess other users' data.
