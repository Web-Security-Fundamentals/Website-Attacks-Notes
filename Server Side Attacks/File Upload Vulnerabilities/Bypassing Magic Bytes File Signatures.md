# Bypassing Magic Bytes (File Signatures)

When developers realize that checking the filename extension and the `Content-Type` header is insecure, they implement "Magic Byte" checking. This is the most thorough way to check a file's type.

Almost all files have a specific signature (a "magic number") in their very first few bytes of data that identifies what they are. 
*   A JPEG file always starts with the hex bytes: `FF D8 FF E0`
*   A PNG always starts with: `89 50 4E 47`

The server opens the uploaded file, reads the first few bytes, and checks if it matches a valid image signature. If it doesn't, it rejects the file.

**The Exploit:**
Hackers bypass this by simply creating a "Frankenstein" file. 

They open a hex editor, take a malicious PHP script, and paste the exact magic bytes of a JPEG (`FF D8 FF E0`) at the very top of the file, right before the `<?php` tag.

When the server checks the file, it sees the JPEG signature at the top and says, "Yep, this is a safe JPEG!" and saves it as `shell.php`. 

When the hacker navigates to the file, the web server's PHP engine runs it. The PHP engine ignores the weird garbage (the image bytes) at the top of the file and only executes the code inside the `<?php` tags, granting the hacker a web shell.

**Where to Look (Golden Points):**
*   **Strict Filters:** If a site refuses your `.php` file even after you spoof the `Content-Type`, they are likely checking magic bytes. Open your shell in a text editor and literally type `GIF89a;` (the magic bytes for a GIF) at the very top line, and try uploading it again.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
