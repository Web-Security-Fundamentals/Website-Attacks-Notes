# Double Extension Bypasses

A double extension attack is a clever way to trick both the security filters and the web server itself.

Hackers name their malicious file something like `shell.php.jpg`.

**Why they do it:**
Many poorly written security filters only look at the very end of the filename. The filter asks, "Does this end in `.jpg`?" It sees that it does, and allows the upload.

**How it executes:**
The danger depends heavily on how the web server (like Apache) is configured to handle files.

In some older or misconfigured Apache setups, if the server encounters a file extension it doesn't recognize (or if it's configured loosely), it reads from right to left until it finds an extension it *does* recognize.

It looks at `shell.php.jpg`. 
1. It sees `.jpg`. "Okay, it's an image."
2. But then it sees `.php` right before it. If the server is configured to execute anything containing `.php`, it might decide, "Actually, I'll run this through the PHP engine just in case."

The malicious script executes, and the hacker gets a shell.

**Where to Look (Golden Points):**
*   **Apache Servers:** This trick is most famously associated with Apache servers and their `AddHandler` configurations.
*   **Combinations:** Try endless combinations like `shell.jpg.php`, `shell.php.jpg`, `shell.php.blah`. See how the server renames or processes the file.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
