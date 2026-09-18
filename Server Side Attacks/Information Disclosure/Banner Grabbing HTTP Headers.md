# Banner Grabbing (HTTP Headers)

Every time a web server responds to a request, it sends metadata in the form of HTTP Headers. By default, most web servers proudly announce exactly what software they are running.

**The Flaw (Chatty Headers):**
A typical HTTP response might include:
`Server: Apache/2.4.49 (Debian)`
`X-Powered-By: PHP/7.4.3`

**The Impact:**
While this doesn't directly hand the hacker a password, it drastically reduces the amount of work they have to do. 

If a hacker knows you are running Apache version 2.4.49, they don't have to waste time testing IIS exploits or Nginx exploits. They go directly to an exploit database (like Exploit-DB), search for "Apache 2.4.49," find a known critical vulnerability (like the famous CVE-2021-41773 path traversal flaw), and execute it. 

It turns a blind guessing game into a targeted, surgical strike.

**Where to Look (Golden Points):**
*   **Response Headers:** Always look at the raw HTTP response headers in Burp Suite. Look for `Server`, `X-Powered-By`, or `X-AspNet-Version`. Good security posture dictates that these headers should be removed or obfuscated (e.g., just returning `Server: webserver`) to slow down attackers.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
