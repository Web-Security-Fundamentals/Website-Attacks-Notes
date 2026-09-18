# GET Requests and CSRF

In web development, `GET` requests (like visiting a URL) are only supposed to be used to retrieve information (like viewing a profile). They should never be used to change things (like updating a password).

When developers break this rule and use `GET` requests for state-changing actions, they make CSRF attacks incredibly easy to pull off.

If a password change looks like this:
`GET https://site.com/change_password?new=hacked123`

The hacker doesn't even need to build a fake website with hidden forms. They can just embed that URL into an image tag on a forum:
`<img src="https://site.com/change_password?new=hacked123">`

When you view the forum page, your browser tries to load the "image." It silently reaches out to the URL, attaches your cookies, and instantly changes your password without you ever clicking a link.

**Where to Look (Golden Points):**
*   **URL Actions:** Look for URLs that contain action words like `?action=delete`, `?update=true`, or `?transfer=funds`. If you can trigger a change just by pasting a URL into your browser, it is highly vulnerable to CSRF.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
