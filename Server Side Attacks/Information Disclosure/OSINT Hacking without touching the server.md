# OSINT: Hacking without touching the server

Information Disclosure isn't always found on the website itself. Often, the most sensitive data is leaked by the company's employees on public platforms. This is called Open Source Intelligence (OSINT).

**The Exploit (GitHub Dorks):**
Developers frequently work on public code repositories like GitHub. Even if the main company repository is private, a junior developer might copy a piece of code containing the company's master AWS keys and paste it into their own personal, public GitHub repository to ask for help or save it for later.
Hackers use specialized search queries (GitHub Dorks) to scour all of GitHub for `@company.com` combined with words like `password`, `API_KEY`, or `credentials`.

**Other OSINT Vectors:**
*   **Stack Overflow:** Developers posting exact stack traces or snippets of vulnerable code asking for debugging help.
*   **Trello / Jira:** Companies accidentally leaving their project management boards public, revealing the exact architecture, internal IPs, and upcoming security patches of their infrastructure.
*   **Wayback Machine:** Using the Internet Archive to look at old versions of the company's website to find developer comments or hidden links that were removed from the live site.

**Where to Look (Golden Points):**
*   **Off-Site Recon:** Before you even send a single packet to the target server, spend an hour searching Google, GitHub, and Shodan for the company's domain name. You will almost always find leaked credentials or staging servers.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
