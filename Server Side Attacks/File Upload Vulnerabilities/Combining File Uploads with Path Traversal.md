# Combining File Uploads with Path Traversal

Sometimes, a developer secures the upload directory perfectly. Even if you upload a `.php` shell, the server is configured so that *nothing* in the `/uploads/` folder is allowed to execute. It will just display as plain text.

Hackers bypass this by combining the upload with a Path Traversal attack. They don't just want to upload the file; they want to upload it to a *different* folder on the server where scripts *are* allowed to run.

**The Exploit:**
When a file is uploaded, the browser sends the filename: `filename="shell.php"`.

The hacker intercepts this and changes the filename to: `filename="../../../var/www/html/shell.php"`.

If the server doesn't sanitize the filename, it takes that string and appends it to its upload directory. 
It tries to save to: `/var/www/html/uploads/../../../var/www/html/shell.php`

The `../` commands tell the operating system to move up a directory. The file escapes the secure `/uploads/` folder and saves itself in the main, public-facing website directory, where it can be executed freely.

**Where to Look (Golden Points):**
*   **Filename Parameters:** Always tamper with the `filename=` parameter in a multipart form request. Try injecting `../`, `..%2f`, or absolute paths like `/etc/cron.d/malicious_job`.
*   **Overwriting Files:** You can also use this to overwrite critical system files, like replacing the website's main `index.php` with your own defaced homepage.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
