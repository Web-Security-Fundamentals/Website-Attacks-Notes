# Identifying the Template Engine

Once you see `49` printed on the screen, you know you have an SSTI vulnerability. But to turn that math into Remote Code Execution (RCE), you need to know *which* template engine you are hacking, because they all speak different languages.

**The Decision Tree Methodology:**
Hackers use a series of payloads designed to succeed or fail in specific ways, acting like a flowchart to identify the engine.

1.  **Test 1:** `${7*7}`
    *   If it returns `49`, it might be Java (FreeMarker/Velocity) or Ruby (ERB).
2.  **Test 2:** `{{7*7}}`
    *   If it returns `49`, it might be Python (Jinja2/Tornado) or PHP (Twig).
3.  **Test 3 (The Tiebreaker):** `{{7*'7'}}`
    *   If it returns `49` (7 times 7), the engine is evaluating strings as numbers (likely Twig).
    *   If it returns `7777777` (the string '7' printed 7 times), the engine is multiplying strings (definitely Python/Jinja2).

**Where to Look (Golden Points):**
*   **Error Messages:** Often, the easiest way to identify the engine is to intentionally break it. Inject `{{ invalid_variable_name() }}` or unclosed braces `{{ `. The resulting server error will usually proudly announce the name of the template engine (e.g., `Twig_Error_Syntax` or `jinja2.exceptions.TemplateSyntaxError`).

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
