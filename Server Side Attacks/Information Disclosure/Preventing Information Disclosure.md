# Preventing Information Disclosure

Preventing data leakage requires strict operational security (OpSec) and careful configuration across the entire development lifecycle.

**1. Disable Verbose Errors in Production:**
Application frameworks (like Django, Laravel, Express) all have a setting like `DEBUG = True`. This must strictly be set to `False` on the live server. The application should catch all errors and return a generic "An error occurred" page to the user, while logging the actual stack trace securely into an internal, private log file.

**2. Strip Metadata and Headers:**
Configure the web server (Nginx/Apache) to remove the `Server` and `X-Powered-By` headers. 

**3. Protect Sensitive Folders:**
Ensure that Directory Browsing is explicitly disabled on the web server. Configure the server to return a 403 Forbidden or 404 Not Found if a user attempts to access `.git/`, `.env`, or any `.bak` files.

**4. Code Review and Secrets Scanning:**
Companies should implement automated tools in their Git pipelines (like TruffleHog or GitGuardian) that scan every line of code for API keys and passwords *before* it is allowed to be deployed to the server.

**Where to Look (Golden Points):**
*   **As a Tester:** Information disclosure is a mindset. Never dismiss a weird error message or a hidden HTML comment. A single leaked internal IP address or developer note can be the exact puzzle piece you need to chain together a massive exploit.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
