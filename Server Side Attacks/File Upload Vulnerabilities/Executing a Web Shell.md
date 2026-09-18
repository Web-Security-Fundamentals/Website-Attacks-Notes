# Executing a Web Shell

A "web shell" is a malicious script (usually written in PHP, ASP, or JSP, depending on what the server uses) that acts like a backdoor. 

It provides a graphical interface or a command-line prompt directly in the hacker's browser, allowing them to send commands to the web server's operating system.

**The Attack:**
1.  **The Code:** A hacker writes a tiny, one-line PHP web shell: `<?php system($_GET['cmd']); ?>`
2.  **The Upload:** They save it as `shell.php` and upload it to the website's avatar upload feature. The website is poorly secured and saves it to `site.com/images/avatars/shell.php`.
3.  **The Execution:** The hacker opens their browser and navigates to the file, adding a command to the URL: 
    `site.com/images/avatars/shell.php?cmd=whoami`
4.  **The Result:** The web server runs the PHP code. The `system()` function takes the command `whoami`, runs it on the underlying Linux or Windows server, and prints the result to the screen. The hacker now has full control over the machine.

**Where to Look (Golden Points):**
*   **Understanding the Server:** To upload a web shell, you must know what language the backend server runs. If the site is built in PHP, you upload a `.php` shell. If it's a Microsoft server (IIS), you upload `.aspx`. If you upload a PHP shell to a Java server, it will just display as plain text and won't execute.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
