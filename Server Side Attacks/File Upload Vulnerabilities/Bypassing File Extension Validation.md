# Bypassing File Extension Validation

When developers realize file uploads are dangerous, their first defense is usually a blacklist of file extensions. They write code that says: "If the filename ends in `.php`, `.exe`, or `.sh`, block the upload."

This is extremely weak because hackers have dozens of ways to bypass simple extension checks.

**How Hackers Bypass It:**

1.  **Alternative Extensions:** If the server blocks `.php`, it might not block older or alternative PHP extensions like `.php3`, `.php4`, `.php5`, `.phtml`, or `.phar`. The web server might still execute these perfectly.
2.  **Capitalization:** If the filter is case-sensitive and blocks `.php`, a hacker might upload `shell.PhP` or `shell.PHP`. Windows servers, in particular, treat `.PHP` and `.php` as exactly the same thing.
3.  **Null Byte Injection:** Hackers can use a trick from older programming languages (C/C++) by injecting a "Null Byte" (`%00`) into the filename: `shell.php%00.jpg`. 
    The web application's filter sees `.jpg` at the very end and approves the file. But when the file is handed to the underlying operating system to be saved, the OS sees the null byte (which means "end of string") and stops reading, saving the file as `shell.php`.

**Where to Look (Golden Points):**
*   **Fuzzing Extensions:** Whenever you test an upload form, don't just try `.php`. Use an automated tool (like Burp Suite Intruder) to try hundreds of obscure file extensions to see which ones slip past the filter.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
