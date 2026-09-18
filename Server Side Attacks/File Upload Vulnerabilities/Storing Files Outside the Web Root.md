# Storing Files Outside the Web Root

The absolute best defense against malicious file uploads is structural: you prevent the web server from being able to reach the files entirely.

The "web root" (often a folder like `/var/www/html/` or `C:\inetpub\wwwroot\`) is the main folder of the website. If a file is inside this folder, a user can type its name into their browser (e.g., `site.com/file.jpg`) and the web server will serve it or execute it.

**The Solution:**
If you save uploaded files *outside* the web root (e.g., in `/var/uploaded_files/`), the web server cannot see them. If a hacker uploads `shell.php`, they cannot navigate to `site.com/shell.php` because the file physically isn't in the website's folders.

**How do users see their pictures then?**
The developer creates a specific, secure script to fetch them. 
Instead of linking directly to the image, the HTML says: `<img src="/fetch_image?id=50">`. 
The `fetch_image` script securely grabs the file from the hidden `/var/uploaded_files/` folder and streams the raw image bytes to the user, without ever executing it.

**Where to Look (Golden Points):**
*   **Direct Links:** When you upload an image, right-click and "Open Image in New Tab". Look at the URL. If it's a direct path like `/uploads/2024/my_pic.jpg`, the files are inside the web root, and the site is a prime target for web shells. If it's a script like `/download.php?file=my_pic.jpg`, they are likely storing them securely outside the web root.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
