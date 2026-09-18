# What is Information Disclosure?

Information Disclosure (also called Data Leakage) happens when a website unintentionally reveals sensitive information to users who shouldn't see it. 

Unlike SQL Injection or XSS, which require complex exploits, Information Disclosure is often just a matter of the website being too talkative or a developer forgetting to clean up their workspace.

**Why it matters:**
While leaking a server version number might not seem dangerous on its own, Information Disclosure is the **reconnaissance phase** of hacking. 

Hackers use small pieces of leaked information to build a complete picture of the target. If they find an error message that reveals the site uses `Apache Struts version 2.3.15`, they don't need to guess anymore; they can just go download the specific exploit code for that exact version and take over the server in seconds.

**Common Types of Leaked Data:**
*   **Technical Data:** Software versions, internal IP addresses, database schemas, and stack traces.
*   **Sensitive Business Data:** Hidden API keys, employee emails, customer PII, or internal company memos.
*   **Source Code:** The actual programming logic of the application.

**Where to Look (Golden Points):**
*   **Everywhere:** You don't "hack" for Information Disclosure; you observe. It requires meticulously reading every single HTTP response, every error message, every comment in the HTML, and every JavaScript file.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
