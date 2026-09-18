# Path Traversal vs. Local File Inclusion (LFI)

These two terms are often used interchangeably, but there is a distinct and important technical difference regarding what the server does with the file.

**Path Traversal (Directory Traversal):**
*   **The Action:** The server reads the file and returns its contents to the user as raw text or data.
*   **The Impact:** Information Disclosure. The hacker can read passwords and source code, but the server does not execute the code inside the file.
*   **Example:** A script designed to download PDF receipts is tricked into downloading `/etc/passwd` instead.

**Local File Inclusion (LFI):**
*   **The Action:** The server reads the file and **executes it as code** within the context of the running application.
*   **The Impact:** Remote Code Execution (RCE). If the hacker can put malicious code in a file anywhere on the server, LFI will execute it.
*   **Example:** A PHP script uses `include($_GET['page']);`. If the hacker provides a path to a text file containing PHP code, the server runs that code. 

**Summary:**
Path Traversal is about *reading* things you shouldn't. LFI uses Path Traversal to *execute* things you shouldn't.

**Where to Look (Golden Points):**
*   **Dynamic Pages:** LFI is almost exclusively found in features that dynamically build a webpage based on a parameter. For example, `site.com/index.php?page=about.php`. If changing `about.php` to `contact.php` changes the whole layout of the page, it's highly likely it's vulnerable to LFI.

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
