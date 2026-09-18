# Preventing DOM-Based XSS

Because DOM vulnerabilities happen entirely in the browser, server-side protections (like escaping output in PHP or using a WAF) do not work. The defense must be written in the frontend JavaScript.

**The Golden Rule: Never trust data, and always use safe Sinks.**

**1. Avoid Dangerous Sinks (The Best Defense):**
Developers should stop using functions that execute HTML or code.
*   Instead of using `element.innerHTML` (Dangerous), they should use `element.textContent` or `element.innerText` (Safe). These properties treat the input strictly as text. If you pass `<script>` into `textContent`, it just prints the word "<script>" on the screen; it doesn't execute it.

**2. Context-Aware Encoding:**
If a developer *must* use `innerHTML` (for example, to render formatted text), they cannot just dump the data in. They must use a dedicated client-side sanitization library, like **DOMPurify**. 
DOMPurify takes untrusted HTML, strips out all dangerous tags (like `<script>`, `onerror`), and returns clean, safe HTML that can be passed to `innerHTML`.

**3. Use Safe Frameworks:**
Modern frontend frameworks like React, Angular, and Vue have built-in defenses against DOM XSS. By default, when you render a variable in React (e.g., `<div>{userInput}</div>`), React automatically encodes the output, neutralizing the threat. Vulnerabilities usually only occur in these frameworks when developers intentionally bypass the security (e.g., using `dangerouslySetInnerHTML` in React).

**Where to Look (Golden Points):**
*   **As a Tester:** If you know a site is built on React or Angular, finding a standard DOM XSS is very hard. You must hunt for the specific "escape hatches" developers use when they get lazy (like `bypassSecurityTrustHtml` in Angular or `dangerouslySetInnerHTML` in React).

<br>

# Prevention / Mitigation
*   **Avoid Dangerous Sinks:** The best defense is to avoid using dangerous JavaScript functions (like `innerHTML`, `document.write`, or `eval()`) entirely. Use safer alternatives like `textContent` or `innerText` which treat data purely as text, not code.
*   **Use DOMPurify:** If you absolutely must use a dangerous sink (like rendering rich HTML from user input), pass the input through a robust, heavily tested sanitization library like DOMPurify to strip out malicious scripts before rendering.
*   **Client-Side Context-Aware Encoding:** Ensure that data extracted from a source (like the URL) is properly encoded based on where it is being placed (e.g., URL-encoding if placing it in an `href`, HTML-encoding if placing it in the DOM).
