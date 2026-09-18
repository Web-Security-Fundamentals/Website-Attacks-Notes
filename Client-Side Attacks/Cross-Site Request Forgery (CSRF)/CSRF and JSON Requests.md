# CSRF and JSON Requests

Many modern websites use APIs that communicate strictly in JSON format. A common myth is that JSON makes you immune to CSRF. While it makes it much harder for attackers, it is not a silver bullet.

Traditional CSRF relies on HTML forms, which cannot natively send JSON. If a hacker tries to send JSON using a standard form, the browser messes up the formatting, and a strict API will reject it.

Furthermore, browsers have strict rules (CORS) that prevent a hacker's website from using JavaScript to manually forge a perfect JSON request and attach your cookies without the API's permission.

**However, bypasses exist:**
*   **Lenient APIs:** If the API checks the data but ignores the `Content-Type` header, a hacker can use a clever trick with a standard HTML form to make the data *look* exactly like JSON, tricking the API into accepting it.
*   **Misconfigured CORS:** If the API is configured too permissively, it might actually give the hacker's website permission to send the JSON request.

**Where to Look (Golden Points):**
*   **Content-Type Checking:** Intercept a JSON POST request. Change the `Content-Type` header from `application/json` to `text/plain` or `application/x-www-form-urlencoded`. If the server still processes the request, it is highly vulnerable to CSRF via HTML forms.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
