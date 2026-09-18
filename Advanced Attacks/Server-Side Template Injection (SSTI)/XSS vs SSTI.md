# XSS vs. SSTI

Cross-Site Scripting (XSS) and Server-Side Template Injection (SSTI) often look identical at first glance, but their impact is vastly different.

**The Similarities:**
*   Both involve injecting code into a webpage.
*   Both are often discovered when user input is reflected back on the screen.

**The Critical Difference:**
*   **XSS (Client-Side):** You inject HTML or JavaScript (e.g., `<script>alert(1)</script>`). The server doesn't care; it just saves the text and sends it to the victim. The malicious code executes in the **Victim's Web Browser**. It can steal the victim's cookies, but it cannot touch the server.
*   **SSTI (Server-Side):** You inject template syntax (e.g., `{{ 7*7 }}`). The **Web Server** sees this syntax, stops, and executes it *before* sending the page to anyone. The code executes on the backend server. It can delete the server's database, steal internal passwords, and compromise the entire company.

**Where to Look (Golden Points):**
*   **The Trap:** If you inject `{{ 7*7 }}` and the website literally displays the text `{{ 7*7 }}` on the screen, there is NO SSTI. The server ignored it. However, if the website displays `49`, the server processed it. Always test for SSTI before XSS; finding an SSTI means you just won the game, while XSS is just the first step.

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
