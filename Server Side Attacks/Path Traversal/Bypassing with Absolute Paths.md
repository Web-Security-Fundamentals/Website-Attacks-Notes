# Bypassing with Absolute Paths

Sometimes developers write a filter that is actually impenetrable to `../` sequences. They perfectly strip or block any attempt to use dot-dot-slash.

However, they forget that there is more than one way to navigate a file system.

Instead of using a **relative path** (using `../` to navigate relative to the current folder), a hacker can try using an **absolute path** (providing the exact, full location of the file starting from the root of the hard drive).

**The Attack:**
The vulnerable code is:
`Fetch_File( "/var/www/html/downloads/" + User_Input )`

The developer's filter completely blocks any input containing `../`.

The hacker simply inputs: `/etc/passwd`

The server stitches it together:
`/var/www/html/downloads//etc/passwd`

In many operating systems, if an application tries to open a file path that contains a double slash `//`, or if it encounters a root directory marker `/` in the middle of a string, it simply resets the path and starts from the root. 

The OS ignores the `/var/www/html/downloads/` part entirely, and just fetches `/etc/passwd`, bypassing the filter completely without using a single `../`.

**Where to Look (Golden Points):**
*   **Windows Servers:** Absolute path bypasses are very common on Windows. If `../` is blocked, try inputting full drive letters like `C:\Windows\win.ini` or `C:/Windows/win.ini`.
*   **Always Test Both:** Whenever you test a file parameter, your methodology should always be: 1) Try standard file, 2) Try relative traversal (`../../`), 3) Try absolute traversal (`/etc/passwd`).

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
