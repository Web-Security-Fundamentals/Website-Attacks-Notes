# Best Practices for Secure File Uploads

Because file uploads are so dangerous, securing them requires multiple layers of defense. If one layer fails, the others should stop the hacker.

1.  **Store Outside Web Root:** As discussed, never save files in a place where a user can navigate to them directly via a URL.
2.  **Rename the File:** Never trust the user's filename. When a file is uploaded, generate a completely random, secure UUID (like `8f14e45fceea167a5a36dedd4bea2543`) and use that as the filename on the server. This prevents Path Traversal and removes malicious extensions.
3.  **Strict Whitelists:** Use a strict whitelist of allowed extensions (e.g., ONLY allow `.jpg`, `.png`, `.pdf`). Never use a blacklist (blocking `.php`, `.exe`), as hackers will always find a bypass.
4.  **Validate Magic Bytes:** Check the file content signature to ensure the file is what it claims to be.
5.  **Remove Execution Permissions:** Configure the folder where files are stored so that the operating system explicitly denies execution rights. Even if a script is uploaded, the server physically cannot run it.
6.  **Strip Metadata/Rewrite Images:** Run uploaded images through an image processing library to strip out EXIF data, malicious comments, or hidden payloads (like PHP code hiding inside image metadata).

**Where to Look (Golden Points):**
*   **As a Tester:** Your goal is to find which of these layers is missing. If they rename the file, you can't upload a shell. But if they don't strip metadata, you might still be able to exploit other users via XSS hidden in an image.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
