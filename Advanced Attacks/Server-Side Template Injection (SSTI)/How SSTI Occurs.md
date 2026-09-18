# How SSTI Occurs

SSTI happens when a developer makes a fundamental mistake in how they use the template engine.

**The Correct Way:**
The developer creates a static template file: `Hello, {{ name }}`.
Then, they pass user input into the `name` variable.
If the user inputs `{{ 7 * 7 }}`, the engine just treats it as a string and outputs: `Hello, {{ 7 * 7 }}`. (Safe).

**The Flaw (The Incorrect Way):**
Sometimes developers want to allow users to customize their own pages or emails. Instead of using a static template file, they take the user's input and *build* a new template out of it on the fly.

`template_string = "Hello, " + userInput;`
`render(template_string);`

**The Exploit:**
If the user inputs `{{ 7 * 7 }}`, the template string becomes: `Hello, {{ 7 * 7 }}`.
Because the server is rendering this *entire string* as a template, the engine sees the curly braces and says, "Ah! A command to evaluate!"
It calculates the math and outputs: `Hello, 49`.

The hacker has successfully forced the server to execute arbitrary logic (math) inside the template engine.

**Where to Look (Golden Points):**
*   **The Math Test:** The universal test for SSTI is injecting math equations wrapped in various template syntax: `{{ 7 * 7 }}`, `${ 7 * 7 }`, `<%= 7 * 7 %>`. If the website returns `49`, you have 100% confirmation of an SSTI vulnerability.

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
