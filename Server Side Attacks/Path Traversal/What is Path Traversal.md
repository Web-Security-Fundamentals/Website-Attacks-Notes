# What is Path Traversal?

A Path Traversal (or Directory Traversal) vulnerability allows a hacker to escape the folder where a website is supposed to be running, and snoop around the rest of the web server's hard drive.

Normally, a web server restricts access to a specific "public" folder, usually called something like `/var/www/html/`. Users are only supposed to see files inside that folder, like images or HTML pages.

A vulnerability occurs when the website takes a file name from the user and uses it to fetch a file, but doesn't properly sanitize the input. 

If a website fetches an image like this:
`site.com/get-image?file=cat.jpg`

A hacker can change the input to tell the server to move backward out of the public folder and into the private system folders, allowing them to read sensitive files like passwords, configuration files, or source code.

**Where to Look (Golden Points):**
*   **File Fetching Endpoints:** Look for URLs that contain parameters like `?file=`, `?doc=`, `?page=`, `?folder=`, or `?image=`.
*   **Language Translators:** Features that load language files (e.g., `?lang=en.json`).
*   **Template Engines:** Systems that load templates dynamically from the disk.

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
