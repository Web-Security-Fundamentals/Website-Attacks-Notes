# Bypassing Filters for Path Traversal

When developers realize their file-fetching script is vulnerable, they often write a simple filter to delete any `../` sequences they find in the user's input. Hackers can bypass these filters easily.

**1. Recursive Stripping (The "One-Pass" Flaw):**
If a developer writes a filter that searches for `../` and deletes it *once*, the hacker just doubles up the payload: `....//` or `..././`.
When the filter runs, it deletes the inner `../`, leaving behind a perfectly formed `../` that goes to the operating system.
`....//` -> Filter removes `../` -> `../` remains!

**2. URL Encoding:**
Filters often check the input before the web server fully decodes it. Hackers replace the characters with their URL-encoded equivalents.
*   `.` becomes `%2e`
*   `/` becomes `%2f`
Payload: `%2e%2e%2f%2e%2e%2fetc/passwd`
The filter sees no `../`, approves it, and then the backend server decodes it and executes the traversal.

**3. Double URL Encoding:**
If the server decodes the input once and then runs the filter, hackers encode it *twice*.
*   `%2f` becomes `%252f`
Payload: `%252e%252e%252fetc/passwd`
The server decodes it once (getting `%2e%2e%2f`), the filter sees no `../`, and then a backend process decodes it a second time, triggering the exploit.

**Where to Look (Golden Points):**
*   **WAF Bypasses:** If a Web Application Firewall blocks your standard `../`, try 16-bit Unicode encoding (`%u002e%u002e%u002f`) or overlong UTF-8 encoding. There is almost always a character encoding that a simple filter will miss.

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
