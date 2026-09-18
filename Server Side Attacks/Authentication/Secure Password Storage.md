# Secure Password Storage

If a hacker manages to download a website's database, the first thing they look for is the user table. How the developer stored the passwords determines whether the hack is a minor inconvenience or a catastrophic disaster.

**1. The Worst Way: Plain Text**
Storing passwords exactly as the user typed them (`password: "Secret123"`). If the database is stolen, the hacker instantly has every user's password. 

**2. The Bad Way: Simple Hashing (MD5 / SHA1)**
A hash is a one-way mathematical function that scrambles a password into a fixed string (e.g., `Secret123` becomes `abc...99`). The database stores the hash, not the password. 
*The Flaw:* Hackers have pre-computed lists (Rainbow Tables) of billions of passwords and their hashes. They can instantly look up the hash and find the original password. Also, simple hashing is too fast. A modern graphics card can guess billions of passwords a second.

**3. The Better Way: Salted Hashing**
The developer adds a random string of characters (a "salt") to the password before hashing it. 
`Hash( "Secret123" + "RandomSaltX9q" )`
*The Fix:* This defeats Rainbow Tables, because every single user's hash is unique, even if they have the exact same password.

**4. The Best Way: Key Derivation Functions (Bcrypt, Argon2)**
These are algorithms explicitly designed to be slow and computationally expensive. 
*The Fix:* If a hacker tries to brute-force a Bcrypt hash, instead of guessing billions of passwords a second, their computer can only guess a few hundred a second. It makes cracking the stolen database mathematically and financially impossible for all but the weakest passwords.

**Where to Look (Golden Points):**
*   **Password Length Limits:** If a website tells you "Your password cannot be longer than 16 characters," it is a massive red flag that they are using outdated legacy systems or flawed encryption instead of modern hashing (which can handle passwords of any length).
*   **Forgot Password:** If you click "Forgot Password" and the website emails you your *actual, current password* in plain text, you must flee immediately. It means they are storing passwords in plain text or using two-way encryption instead of one-way hashing.

<br>

# Prevention / Mitigation
*   **Enforce Strong Passwords:** Require passwords that are long and complex, and check them against known lists of breached passwords (e.g., HaveIBeenPwned API).
*   **Implement Multi-Factor Authentication (MFA):** This is the strongest defense against credential stuffing and phishing.
*   **Secure Session Management:** Generate highly random session IDs, set the `HttpOnly` and `Secure` flags on cookies to prevent theft via XSS, and ensure proper invalidation upon logout.
