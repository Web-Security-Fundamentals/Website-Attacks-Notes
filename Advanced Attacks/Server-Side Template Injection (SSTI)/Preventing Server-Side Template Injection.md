# Preventing Server-Side Template Injection

Preventing SSTI is simple in concept, but requires developers to fundamentally change how they handle user input in templates.

**1. Never Build Templates from User Input (The Rule):**
The golden rule is: **User input should only ever be passed as *data* to an existing template, never as the *structure* of the template itself.**

*   **Vulnerable:** `render("Hello " + userInput);` (Building a template from a string)
*   **Secure:** `render("hello_template.html", context={"name": userInput});` (Using a static file and passing data safely).

**2. Logic-less Templates:**
If you must allow users to customize their templates (e.g., in a marketing email software), use a "Logic-less" template engine like Mustache. These engines are designed to ONLY substitute variables and explicitly cannot execute math, function calls, or complex logic.

**3. Strict Sandboxing:**
If you must use a powerful engine (like Twig or Jinja2) with user-supplied templates, you must enable its strict "Sandbox" mode. This feature disables access to underlying language features (like `__class__` in Python or `_self` in PHP) and restricts the template to a very small list of pre-approved, safe functions.

**Where to Look (Golden Points):**
*   **As a Tester:** If you find a feature that allows users to write their own email templates, invoices, or customized profile pages using macros, you should immediately spend significant time fuzzing that feature with SSTI payloads. It is one of the most common places developers fail to implement sandboxes.

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
