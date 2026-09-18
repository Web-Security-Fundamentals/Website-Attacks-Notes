# The .git Directory Leak

This is one of the most critical and embarrassing forms of information disclosure.

Modern developers use Git to manage their code. Git stores the entire history of the project—every change, every deleted file, every developer comment—in a hidden folder named `.git`.

**The Flaw:**
When deploying the website to the live server, developers often just copy the entire project folder, accidentally including the hidden `.git` folder. They place it in the public web directory (`/var/www/html/`).

**The Exploit:**
A hacker navigates to `site.com/.git/config`. If they can read that file, the entire repository is exposed.

The hacker doesn't just read one file; they use automated tools (like `git-dumper`) to download the *entire* `.git` folder from the website. 
Once downloaded, they rebuild the entire source code of the website on their own computer. 
They can browse the commit history to find passwords that were hardcoded three years ago and later deleted (Git remembers everything).

**Where to Look (Golden Points):**
*   **The Big Three:** Always manually check for the existence of `/.git/`, `/.svn/`, and `/.env` at the root of every web application you test. If any of them are accessible, the site is fully compromised.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
