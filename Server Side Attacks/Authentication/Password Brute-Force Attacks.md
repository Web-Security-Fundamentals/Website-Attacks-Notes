# Password Brute-Force Attacks

A brute-force attack is the digital equivalent of a burglar trying every single key on a massive keyring until one finally opens the door.

Instead of keys, the hacker uses automated software (like Burp Suite Intruder or Hydra) to rapidly submit hundreds or thousands of login attempts per second. 

There are a few ways hackers do this:
1.  **Standard Brute-Force:** The hacker targets one specific username (like `admin`) and runs through a massive dictionary of millions of common passwords (like `password123`, `qwerty`, `admin2024`) until they get a hit.
2.  **Password Spraying:** Instead of trying a million passwords on one account (which usually locks the account and raises alarms), the hacker tries just three very common passwords (like `Fall2024!`, `Welcome1`) against a list of ten thousand different usernames. This is much stealthier and often bypasses account lockouts.

**Where to Look (Golden Points):**
*   **Login Pages:** The obvious target. Try logging in with the wrong password 20 times in a row. If the site doesn't stop you with a CAPTCHA or an "Account Locked" message, it's highly vulnerable.
*   **API Endpoints:** Many websites protect their main login page, but forget to protect the backend API endpoint (like `/api/v1/auth/login`) used by their mobile app.
*   **Password Reset Forms:** Hackers can sometimes brute-force the 4-digit or 6-digit PIN sent to your phone or email to reset your password.

<br>

# Prevention / Mitigation
*   **Enforce Strong Passwords:** Require passwords that are long and complex, and check them against known lists of breached passwords (e.g., HaveIBeenPwned API).
*   **Implement Multi-Factor Authentication (MFA):** This is the strongest defense against credential stuffing and phishing.
*   **Secure Session Management:** Generate highly random session IDs, set the `HttpOnly` and `Secure` flags on cookies to prevent theft via XSS, and ensure proper invalidation upon logout.
