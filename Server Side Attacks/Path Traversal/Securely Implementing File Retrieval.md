# Securely Implementing File Retrieval

The only way to truly secure file retrieval is to stop trusting the user's input to define the file path. You must decouple the user's request from the actual file system.

**1. Indirect Object References (The Best Way):**
Never pass filenames in the URL. Instead, use safe, random identifiers (like an ID in a database). 
If a user wants to download `receipt_2024.pdf`, the URL should be `?file_id=502`.
The server looks up ID `502` in the database, sees it corresponds to `/secure_vault/receipt_2024.pdf`, and fetches it. The user never interacts with the actual file path, making traversal impossible.

**2. Strict Whitelisting:**
If you must accept a filename, only allow a strict whitelist of known good files. If the input doesn't exactly match `cat.jpg` or `dog.jpg`, reject it.

**3. Using the Base Name (Sanitization):**
If you must allow dynamic filenames, never try to strip `../`. Instead, use a built-in OS function like `basename()`. This function strips away all directory paths and only returns the final filename. 
If a hacker inputs `../../../etc/passwd`, `basename()` instantly chops off the malicious path and just returns `passwd`. The server then safely looks for a file called `passwd` inside the public images folder (which doesn't exist).

**4. Chroot Jails:**
On the server side, configure the web application to run in a restricted "jail" (chroot). This tells the OS that the `/var/www/html/` folder is actually the root of the hard drive. Even if a hacker successfully uses `../../../../`, they hit the invisible wall of the jail and can never access the real `/etc/passwd` file.

**Where to Look (Golden Points):**
*   **As a Tester:** If an application uses random IDs (like `?doc=8a7b6c5d`), Path Traversal is likely impossible. Shift your focus to testing for IDOR instead (can you view someone else's document by changing the ID?).

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
