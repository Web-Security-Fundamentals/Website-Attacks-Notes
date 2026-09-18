# Source Code Leaks (HTML and JavaScript)

Modern websites send massive amounts of code to the user's browser. Developers frequently forget that *everything* sent to the browser is fully visible to the public.

**1. HTML Comments:**
Developers often leave notes for themselves or other team members in the HTML code (e.g., `<!-- TODO: Remove debug admin portal at /hidden-admin before launch -->`). Hackers read these comments to find secret areas of the site.

**2. Hardcoded API Keys in JavaScript:**
If a website needs to talk to a third-party service (like Google Maps or Stripe), it needs an API key. Junior developers often hardcode these secret keys directly into the frontend JavaScript files. A hacker simply opens the JS file, copies the Stripe API key, and starts processing fraudulent refunds.

**3. Hidden Form Fields:**
Developers often pass data between pages using hidden HTML fields (`<input type="hidden" name="discount" value="20">`). While invisible on the screen, they are perfectly visible in the page source and easily manipulated.

**Where to Look (Golden Points):**
*   **View Page Source (Ctrl+U):** This is hacking 101. Always read the raw HTML of interesting pages.
*   **The Debugger:** Open the browser's Developer Tools and look at the "Sources" tab. Comb through the massive `.js` bundle files. Press Ctrl+F and search for keywords like `secret`, `key`, `token`, `password`, `admin`, or `api_`.

<br>

# Prevention / Mitigation
*   **Disable Verbose Error Messages:** Ensure the application is configured to return generic, friendly error pages in production. Stack traces and database errors must only be logged internally.
*   **Remove Developer Comments:** Use build tools and minifiers to strip out all HTML and JavaScript comments before deploying code to production to prevent leaking internal logic or API paths.
*   **Restrict Directory Access:** Ensure the web server (Apache/Nginx) is configured to disable directory listing (`Options -Indexes`), and ensure sensitive folders like `.git/` are strictly blocked from public access.
