# The Impact of Reading Arbitrary Files

Being able to read files off a server's hard drive is catastrophic. A hacker will immediately use Path Traversal to hunt for the "crown jewels" of the application.

Here is what hackers look for:

**1. Passwords and Keys:**
*   `/etc/passwd` and `/etc/shadow` (Linux user accounts and password hashes).
*   SSH keys (`~/.ssh/id_rsa`), allowing the hacker to remotely log into the server and take complete control.
*   Cloud credential files (like `~/.aws/credentials`), giving the hacker access to the company's entire AWS infrastructure.

**2. Application Source Code:**
By reading files like `index.php` or `config.js`, the hacker can read the actual code running the website. This allows them to easily find hidden database passwords, API keys, or uncover other complex vulnerabilities (like SQL injection) by studying the code directly.

**3. Database Configuration Files:**
Every website has a configuration file (like `wp-config.php` for WordPress or `.env` in Node/Laravel) that contains the master password for the database. If a hacker reads this file, the entire database is compromised.

**4. Log Files:**
Server logs often accidentally record sensitive information, like session cookies or passwords that users typed into the wrong fields.

**Where to Look (Golden Points):**
*   **The Target List:** When you find a Path Traversal vulnerability, don't stop at `/etc/passwd`. Your main goal is to find the website's configuration file. If you know they are using WordPress, aim for `../../../wp-config.php`.

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
