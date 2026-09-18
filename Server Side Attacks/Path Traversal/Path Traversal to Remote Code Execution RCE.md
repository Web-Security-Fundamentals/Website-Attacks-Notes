# Path Traversal to Remote Code Execution (RCE)

While Path Traversal is primarily a "read-only" vulnerability, clever hackers can chain it with other features to achieve full Remote Code Execution (RCE) and take over the server.

This usually happens when Path Traversal is combined with a Local File Inclusion (LFI) vulnerability. LFI is when the server doesn't just *read* the file, it actually *executes* the file's code (like a PHP `include()` function).

**The Exploit Chain (Log Poisoning):**
1.  **The Traversal:** The hacker finds a Path Traversal flaw that allows them to include and execute local files.
2.  **The Poisoning:** The hacker needs a file on the server that contains malicious code, but they don't have an upload feature. So, they "poison" a log file. They send a web request to the server with a malicious User-Agent: `User-Agent: <?php system($_GET['cmd']); ?>`. The web server logs this request in its access logs (e.g., `/var/log/apache2/access.log`).
3.  **The Execution:** The hacker uses the Path Traversal vulnerability to include the log file:
    `site.com/page?file=../../../../var/log/apache2/access.log&cmd=whoami`
4.  The server opens the log file, sees the PHP code the hacker injected earlier, executes it, and runs the command. The hacker now controls the server.

**Where to Look (Golden Points):**
*   **PHP Sites:** This escalation is most common in PHP applications that use functions like `include()`, `require()`, or `include_once()`.
*   **Session Files:** Hackers can also poison PHP session files (usually stored in `/tmp/sess_[ID]`) with malicious code and include them via traversal.

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
