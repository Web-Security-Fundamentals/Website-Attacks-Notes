# Directory Listings

A Directory Listing vulnerability happens when a web server is misconfigured to act like a file explorer.

Normally, when you visit a folder on a website (like `site.com/images/`), the server looks for a default file, usually named `index.html` or `index.php`. If it finds it, it displays that webpage.

**The Flaw:**
If there is no `index.html` file in that folder, and the server administrator forgot to disable "Directory Browsing," the server will helpfully generate an HTML page listing every single file and subfolder contained within that directory.

**The Exploit:**
The hacker navigates to `site.com/uploads/` or `site.com/backup/`. 
Instead of a 403 Forbidden error, they see a clickable list of files:
*   `database_backup_2023.sql`
*   `passwords.txt`
*   `old_source_code.zip`

The hacker simply clicks the files to download the entire history and secrets of the company.

**Where to Look (Golden Points):**
*   **URL Truncation:** If you are on a page like `site.com/assets/css/main.css`, manually delete `main.css` from the URL bar and hit enter to visit `site.com/assets/css/`. Keep moving up the directory tree to see if any folders have directory listing enabled.
*   **Common Folders:** Use tools like DirBuster or Gobuster to hunt for common folders like `/backup/`, `/temp/`, `/logs/`, or `/includes/` where developers often forget to put `index.html` files.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
