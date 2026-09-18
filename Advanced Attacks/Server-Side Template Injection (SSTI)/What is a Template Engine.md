# What is a Template Engine?

To understand Server-Side Template Injection (SSTI), you need to know how modern websites generate HTML.

In the old days, developers wrote raw HTML files. If they wanted to show your username, they had to use complex code to manually search the HTML string and insert your name.

Today, developers use **Template Engines** (like Jinja2 for Python, Twig for PHP, or FreeMarker for Java). 
A template is like a fill-in-the-blank form.

The developer writes an HTML template:
`<h1>Welcome back, {{ username }}!</h1>`

The web server takes this template, looks at the database, sees your name is "Alice", and automatically processes the template to output:
`<h1>Welcome back, Alice!</h1>`

The double curly braces `{{ }}` tell the template engine: "This is not normal text. This is a variable or a command that you need to evaluate before sending the page to the user."

**Where to Look (Golden Points):**
*   **The Target:** SSTI only happens when user input is accidentally treated as part of the *template itself*, rather than just data being passed *into* the template. You are looking for places where the website tries to aggressively format or parse the text you submit.

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
