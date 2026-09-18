# What is Cross-Site Scripting (XSS)?

When you visit a website, your browser downloads the site's code (HTML, CSS, and JavaScript) and runs it to display the page. 

Cross-Site Scripting (XSS) happens when a website allows a hacker to sneak their own malicious JavaScript into the page. Because your browser can't tell the difference between the legitimate website code and the hacker's code, it runs the hacker's script without question.

Once the script runs, the hacker is inside your browser. They can steal your login cookies, secretly change your password, or read your private messages, all while you think you're just browsing a safe website.

**Where to Look (Golden Points):**
*   **Search Bars & Results:** Look for sites that display your search term back to you on the screen (e.g., "You searched for: [INPUT]").
*   **Comment Sections & Forums:** Anywhere you can post text that other people will read.
*   **Profile Pages:** Bios, usernames, or status updates that are publicly visible.
*   **Contact Forms:** Messages that get sent to a backend administrator dashboard.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
