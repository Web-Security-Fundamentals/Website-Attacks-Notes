# Bypassing Filters in SSTI

When defending against SSTI, developers or Web Application Firewalls (WAFs) might try to block the curly braces `{{ }}` or block specific words like `class`, `mro`, or `system`.

Hackers use the flexibility of the template languages to bypass these filters.

**1. Alternative Syntax:**
Many template engines allow different syntax. If `{{ }}` is blocked, a hacker might try to use statement blocks `{% %}` instead of expression blocks.
Instead of `{{ 7*7 }}`, they might use `{% if 7*7 == 49 %}Hacked{% endif %}`.

**2. String Concatenation (Bypassing Keyword Filters):**
If the WAF blocks the word `class` (preventing the Jinja2 MRO walk), the hacker can just build the word dynamically.
Blocked: `{{ "".__class__ }}`
Bypass: `{{ ""["__cla"+"ss__"] }}`
The WAF doesn't see the word "class", but the template engine puts it back together before executing it.

**3. Hex Encoding / Unicode:**
Template engines often support string encoding. 
Instead of typing `system`, you provide the hex representation of the word. The engine decodes it before execution, completely blinding the WAF.

**Where to Look (Golden Points):**
*   **The Dictionary:** The template engine is a full programming language. You can use string manipulation, arrays, ASCII conversions, and dynamic variables to obfuscate your payload heavily. If a filter blocks you, treat it like a programming puzzle.

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
