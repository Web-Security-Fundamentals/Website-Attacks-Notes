# Privilege Escalation (Time-of-Check to Time-of-Use)

This specific type of race condition relies on exploiting the tiny window of time between a security check and the actual execution of a privileged action.

**The Flaw (File Upload):**
A server allows users to upload a profile picture. To be safe, it checks if the file is a virus.
1. Save the user's file to a temporary folder: `/tmp/upload.php`
2. Run an antivirus scan on `/tmp/upload.php`. *(Time of Check)*
3. If it's a virus, delete it immediately. If it's safe, move it to `/images/profile.jpg`. *(Time of Use)*

**The Exploit:**
The hacker uploads a malicious PHP script (a web shell). 
The server saves it to `/tmp/upload.php`. The antivirus starts scanning it. This scanning process might take 500 milliseconds.

During that tiny 500ms window, the file physically exists on the server! 
The hacker uses a script to constantly request the URL of the temporary file: `GET /tmp/upload.php`.

Before the antivirus finishes scanning and deletes the file, the hacker's HTTP request hits the file. The web server executes the malicious PHP script, granting the hacker full control of the server. The antivirus then deletes the file, but it's too late; the hacker is already inside.

**Where to Look (Golden Points):**
*   **Temporary States:** File uploads, format conversions (e.g., converting a Word doc to a PDF), and temporary password generation are prime targets. If the server puts data in a temporary, accessible state before validating it, you can race to access it.

<br>

# Prevention / Mitigation
*   **Database Locks:** Use database locking mechanisms. For example, use pessimistic locking (`SELECT ... FOR UPDATE`) to physically lock a row (like a user's balance) while a transaction is processing, forcing other requests to wait in line.
*   **Atomic Operations:** Whenever possible, use single, atomic database queries to perform updates (e.g., `UPDATE accounts SET balance = balance - 100 WHERE balance >= 100`) rather than reading the balance, checking it in code, and then updating it.
*   **Rate Limiting is Not Enough:** Do not rely on web application firewalls or basic rate limiting to prevent race conditions. Attackers use single-packet attacks to bypass these entirely; the fix must be in the backend logic.
