# The Magic of the '../' Sequence

The core of a Path Traversal attack is the "dot-dot-slash" (`../`) sequence.

In almost all operating systems (Linux, Windows, macOS), the `../` command means "go up one directory level."

**The Attack in Action:**
Suppose the website's code looks like this:
`Fetch_File( "/var/www/html/images/" + User_Input )`

If the user requests `cat.jpg`, the server safely fetches `/var/www/html/images/cat.jpg`.

But a hacker inputs: `../../../etc/passwd`

The server stitches it together:
`/var/www/html/images/../../../etc/passwd`

When the operating system processes this path, it resolves it step-by-step:
1. Start at `/var/www/html/images/`
2. `../` moves up to `/var/www/html/`
3. `../` moves up to `/var/www/`
4. `../` moves up to `/var/`
5. `../` (Often hackers add extra ones just to be safe. If you are at the root `/`, extra `../` commands just keep you at the root).
6. Finally, it enters the `/etc/` folder and grabs the `passwd` file.

The web server obediently returns the highly sensitive `passwd` file to the hacker's browser.

**Where to Look (Golden Points):**
*   **Fuzzing:** Try injecting sequences like `../../../etc/passwd` into any parameter that looks like it's handling files. (On Windows servers, the target is usually `..\..\..\windows\win.ini`).

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
