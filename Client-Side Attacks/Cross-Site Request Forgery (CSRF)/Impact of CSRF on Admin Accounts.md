# Impact of CSRF on Admin Accounts

A CSRF attack forces the victim's browser to perform an action. Therefore, the damage an attacker can do is entirely dependent on what the victim is allowed to do.

If the victim is a standard user, the attacker might change their email or buy an item using their saved credit card. 

But if the attacker tricks a website **administrator** into clicking the trap link, the impact is catastrophic. 

The attacker can force the admin's browser to send requests to the hidden admin panel. They could:
*   Force the admin to create a new, secret admin account for the hacker.
*   Force the admin to delete the entire user database.
*   Force the admin to change global security settings, opening the door for more severe attacks.

**Where to Look (Golden Points):**
*   **Admin Panels:** Admin interfaces are notoriously less secure than public-facing pages. Always hunt for CSRF vulnerabilities on user management pages, site settings, or plugin installation pages within admin dashboards.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
