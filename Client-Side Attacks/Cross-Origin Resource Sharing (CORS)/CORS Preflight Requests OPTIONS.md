# CORS Preflight Requests (OPTIONS)

The browser is protective. Before it allows a website to send a potentially dangerous Cross-Origin request (like a `DELETE` command, or a `POST` request with custom JSON data), it wants to ask the server for permission *first*. 

This "asking for permission" is called a Preflight Request.

**How it works:**
1.  The JavaScript on `evil.com` tries to send a `DELETE /account` request to `bank.com`.
2.  The browser pauses the script. It says, "Hold on, that's a dangerous action. I need to check if bank.com allows this."
3.  The browser automatically sends a tiny, invisible request using the HTTP `OPTIONS` method. 
    It asks the server: "Hey, someone at `evil.com` wants to send a `DELETE` request. Are you okay with that?"
4.  The server responds. 
    *   If it responds with `Access-Control-Allow-Methods: DELETE` and approves the Origin, the browser gives the green light, and the actual `DELETE` request is sent.
    *   If the server rejects it (or doesn't respond properly), the browser blocks the `DELETE` request from ever leaving the computer.

**Why it matters for hackers:**
If you are trying to exploit a CORS vulnerability to modify data (like changing a password or deleting an account), you must ensure the target server is configured to approve the `OPTIONS` preflight request. If the server denies the preflight, your exploit will fail, even if the ACAO headers look vulnerable.

**Where to Look (Golden Points):**
*   **Preflight Testing:** In Burp Suite, change a `GET` request to an `OPTIONS` request. Add headers like `Access-Control-Request-Method: POST`. See how the server responds. Does it blindly approve any method you ask for?

<br>

# Prevention / Mitigation
*   **Never Use Wildcards with Credentials:** Never configure `Access-Control-Allow-Origin: *` while simultaneously setting `Access-Control-Allow-Credentials: true`. This is a catastrophic misconfiguration that allows any website to steal user data.
*   **Strictly Whitelist Origins:** Define a rigid, hardcoded whitelist of trusted domains that are allowed to access the API. Never dynamically reflect the user's `Origin` header back into the response without checking the whitelist first.
*   **Validate the Protocol:** When whitelisting, ensure you specify the exact protocol (`https://`). `http://trusted.com` should not be treated the same as `https://trusted.com`.
