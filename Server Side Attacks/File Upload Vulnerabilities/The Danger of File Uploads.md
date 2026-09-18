# The Danger of File Uploads

Allowing users to upload files to a web server is like allowing strangers to hand you sealed envelopes and putting them directly into your filing cabinet. 

If a website isn't incredibly careful, a hacker can upload a file that isn't a picture or a PDF, but is actually a malicious computer script (like a PHP or Python file). 

If the hacker can figure out where the website saved that file, they can navigate to it in their browser (e.g., `site.com/uploads/evil_script.php`). 

The web server, trying to be helpful, will look at the file, realize it's a script, and execute it. 

Once that script executes, the hacker has achieved **Remote Code Execution (RCE)**. They can use that script to read the server's passwords, download the entire database, or delete everything on the hard drive.

**Where to Look (Golden Points):**
*   **Profile Pictures / Avatars:** The most common upload feature on the web.
*   **Document Uploads:** Resumes for job applications, receipts for expense reports, or identity verification documents.
*   **Support Tickets:** Many help desks allow you to upload screenshots or logs to help with troubleshooting.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
