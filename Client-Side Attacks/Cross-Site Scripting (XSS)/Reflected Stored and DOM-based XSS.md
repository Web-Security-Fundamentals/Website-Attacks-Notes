# Reflected, Stored, and DOM-based XSS

XSS vulnerabilities are broken down into three categories based on how the malicious script is delivered to the victim.

1.  **Reflected XSS:** The hacker puts the payload inside a link. You click the link, the website takes the payload from the URL, "reflects" it onto the page, and it executes. The hacker has to trick you into clicking their specific, malicious link (like in a phishing email).
2.  **Stored XSS:** The hacker posts the payload permanently on the website, like in a YouTube comment. The server saves it to the database. Anyone who visits that video will automatically download and execute the script. This is highly dangerous because the hacker doesn't need to trick anyone; the website does the work for them.
3.  **DOM-based XSS:** This happens entirely inside the browser. The website's own JavaScript takes dangerous input (like from the URL bar) and throws it directly onto the screen without talking to the server first. 

**Where to Look (Golden Points):**
*   **Reflected:** Look closely at URL parameters (e.g., `?search=`, `?msg=`, `?error=`).
*   **Stored:** Look at any feature that saves data for others to see (Reviews, comments, profiles, message boards).
*   **DOM-based:** Look for sites using heavy client-side frameworks. Check the URL for hash fragments (e.g., `#section1`) being used to change what is displayed on the screen.

<br>

# Prevention / Mitigation
*   **Context-Aware Output Encoding:** The primary defense against XSS. Before rendering any user input in the browser, encode it appropriately for the context (HTML, JavaScript, Attribute, URL).
*   **Content Security Policy (CSP):** Implement a strict CSP to restrict where scripts can be loaded from and prevent the execution of inline scripts, drastically reducing the impact of XSS.
*   **Use Secure Frameworks:** Modern frameworks like React, Angular, or Vue automatically encode output by default, effectively eliminating many traditional XSS vectors.
