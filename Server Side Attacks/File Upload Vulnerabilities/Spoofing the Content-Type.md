# Spoofing the Content-Type

When you upload a file, your browser sends a hidden header to the server called the `Content-Type`. It tells the server what kind of file is coming. 

For a picture, it says `Content-Type: image/jpeg`. For a script, it might say `Content-Type: application/x-php`.

Many developers make the mistake of trusting this header to decide if a file is safe. They write code that says: "Only accept the upload if the Content-Type is image/jpeg."

**The Exploit:**
Hackers know that they can intercept and change anything the browser sends before it reaches the server. 

1.  The hacker selects their malicious `shell.php` file to upload.
2.  They click submit, but intercept the request using a proxy tool.
3.  They find the line that says `Content-Type: application/x-php` and manually delete it, replacing it with `Content-Type: image/jpeg`.
4.  They forward the request to the server.
5.  The lazy server checks the header, sees `image/jpeg`, assumes it's a safe picture, and saves the malicious PHP script to the hard drive. 

**Where to Look (Golden Points):**
*   **Burp Suite Intercept:** This is one of the easiest and most common bypasses. Simply intercept any file upload request, find the `Content-Type` line for the file part of the request, and change it to `image/jpeg` or `image/png`.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
