# Anti-CSRF Tokens

The best way to stop CSRF is by using Anti-CSRF tokens. 

Since a CSRF attack relies on the hacker being able to perfectly guess and forge a request in advance, the website defeats this by adding a secret, unpredictable password (a token) to every single form.

When you log in, the server generates a random string of characters (like `xyz987`) and hides it inside the HTML of your settings page. 

When you click "Update Email," your browser sends your new email AND the secret token `xyz987` to the server. The server checks if the token matches. If it does, the update is successful.

If a hacker tries to launch a CSRF attack from `cute-cats.com`, they can't see the secret token because it's hidden on the bank's website. They send the forged request without the token (or guess it wrong), and the server immediately blocks the transfer.

**Where to Look (Golden Points):**
*   **View Source:** Right-click and inspect a form (like a password change form). Look for hidden inputs named `csrf_token`, `authenticity_token`, or `_token`. If they are missing, the form is likely vulnerable.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
