# How a CSRF Attack Works

A CSRF attack is essentially an ambush. 

1.  **The Setup:** A hacker finds a vulnerability on `bank.com` where transferring money only requires an account number and an amount.
2.  **The Trap:** The hacker builds a fake webpage at `cute-cats.com`. Hidden inside the HTML of this page is a form pre-filled with a command to send $1,000 to the hacker's account on `bank.com`. They add JavaScript to automatically submit this hidden form as soon as the page loads.
3.  **The Lure:** The hacker sends you an email: "Look at these cute cats! -> cute-cats.com".
4.  **The Execution:** You click the link. You are already logged into `bank.com` in another tab. `cute-cats.com` loads, and the hidden form immediately fires off the request to `bank.com`. Your browser obediently attaches your `bank.com` cookies to the request. 
5.  **The Result:** The bank receives a perfectly valid request with your cookies and processes the transfer. You just see pictures of cats.

**Where to Look (Golden Points):**
*   **Predictable Requests:** CSRF only works if the hacker can guess all the parameters needed for the form. If the form requires your current password to make a change, standard CSRF is impossible because the hacker doesn't know your password.

<br>

# Prevention / Mitigation
*   **Implement Anti-CSRF Tokens:** This is the traditional defense. The server generates a unique, unpredictable token when the user logs in and embeds it in every HTML form. The server refuses any state-changing request (POST/PUT/DELETE) that doesn't include the correct token.
*   **Use SameSite Cookie Attributes:** Set the `SameSite=Strict` or `SameSite=Lax` flag on session cookies. This instructs the browser to never send the cookie if the request originated from a different, third-party website, neutralizing the attack.
*   **Require Re-Authentication:** For highly sensitive actions (like changing a password or transferring funds), force the user to re-enter their password to prove the action is intentional.
