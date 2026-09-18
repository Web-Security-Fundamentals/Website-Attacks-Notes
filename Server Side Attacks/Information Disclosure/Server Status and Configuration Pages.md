# Server Status and Configuration Pages

Web servers and application frameworks often have built-in "dashboard" or "status" pages designed to help system administrators monitor the health of the server.

**The Flaw:**
These pages are supposed to be restricted to internal IP addresses only. Frequently, due to misconfigurations in the firewall or routing, they are accidentally exposed to the public internet.

**Examples of Dangerous Pages:**
1.  **Apache `server-status`:** If enabled, `site.com/server-status` shows exactly what every user on the website is doing in real-time, including the exact URLs they are visiting. Hackers monitor this page to steal session tokens passed in URLs.
2.  **PHP `phpinfo()`:** Developers often create a quick file containing `<?php phpinfo(); ?>` to test their setup. This page outputs a massive, highly detailed blueprint of the entire server architecture, including operating system versions, installed modules, and internal file paths.
3.  **Spring Boot Actuators:** In Java Spring applications, endpoints like `/actuator/env` or `/actuator/heapdump` can leak every single environment variable (including database passwords and API keys) or dump the entire raw memory of the server.

**Where to Look (Golden Points):**
*   **Reconnaissance Scanners:** Tools like Nuclei are highly effective at finding these specific, known endpoints. You should always run a scan for common status pages (`/server-status`, `/phpinfo.php`, `/info`, `/actuator`) across the target infrastructure.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
