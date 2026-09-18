# Backup and Temporary Files (.bak, .swp)

Developers are human. When they make changes to code directly on the live production server (which is a terrible practice, but common), they often make a quick backup copy of the file first just in case they break something.

They might rename `config.php` to `config.php.bak` or `config.php.old`.

**The Flaw:**
The web server (like Apache or Nginx) is programmed to execute files ending in `.php`. If you visit `config.php`, the server runs the code and returns a blank screen (because the passwords are kept secret on the backend).

However, the server doesn't know what a `.bak` file is. If a hacker visits `site.com/config.php.bak`, the server assumes it's just a regular text file and serves it directly to the hacker's browser in plain text. The hacker reads the source code and steals the database passwords.

**Vim Swap Files:**
If a developer uses the "Vim" text editor on the server, Vim automatically creates hidden temporary files (like `.config.php.swp`). If the developer's computer crashes, the file is left behind. Hackers can download these `.swp` files and extract the source code.

**Where to Look (Golden Points):**
*   **Fuzzing Extensions:** Whenever you find a sensitive file (like `login.php`), use an automated tool to request dozens of variations: `login.php.bak`, `login.php.old`, `login.php~`, `.login.php.swp`, `login.zip`, `login.tar.gz`.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
