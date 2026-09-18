# Information Disclosure via SSTI

Before jumping to code execution, hackers use SSTI to map out the application and steal secrets stored in the server's environment.

**The Exploit (Exploring the Environment):**
Template engines are designed to have access to specific objects (like the current user, or the server's configuration). If you have SSTI, you can ask the engine to print these objects directly to the screen.

*   **In Python (Jinja2):**
    Injecting `{{ config }}` often dumps the entire configuration dictionary of the Flask/Django web server, including secret database keys, API tokens, and internal paths, straight onto the web page.

*   **In Java (FreeMarker):**
    You can often access environment variables or system properties.

*   **In Ruby (ERB):**
    You might inject `<%= ENV.keys %>` to list every environment variable on the server.

**Where to Look (Golden Points):**
*   **Self-Reflection:** When you confirm SSTI, try injecting `{{ self }}`, `{{ config }}`, `{{ environment }}`, or `{{ request }}`. These common keywords often reveal a massive amount of hidden data about how the backend server is configured.

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
