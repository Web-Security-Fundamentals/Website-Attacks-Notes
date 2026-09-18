# RCE in PHP (Twig / Smarty)

PHP template engines try to be strict, but PHP's inherently loose typing and massive standard library often provide loopholes.

**The Exploit (Twig):**
Twig uses a sandbox, but older versions allowed you to access the `_self` object, which represented the template itself.
`{{ _self.env.registerUndefinedFilterCallback("exec") }}`
`{{ _self.env.getFilter("id") }}`

In newer versions, hackers abuse the `map` or `sort` filters. These filters allow you to pass a function name as a string. In PHP, if you pass the string `"system"` to a function expecting a callback, it executes an OS command!
`{{ ['id'] | map('system') }}`

**The Exploit (Smarty):**
Smarty is notorious because it explicitly allows developers to execute raw PHP code inside templates using the `{php}` tag. If a hacker finds an SSTI in Smarty, they just inject raw PHP:
`{php}system("whoami");{/php}`

If the `{php}` tag is disabled (which it usually is), hackers can still use Smarty's math functions or system execution tags if they aren't properly sanitized:
`{system('ls')}`

**Where to Look (Golden Points):**
*   **Filters and Callbacks:** In PHP template engines, the easiest path to RCE is almost always finding a template "filter" (like `map`, `sort`, or `filter`) that accepts a string, and providing the name of a dangerous PHP function like `system`, `exec`, or `passthru`.

<br>

# Prevention / Mitigation
*   **Logic-Less Templates:** If users need to customize templates (e.g., email builders), use logic-less engines like Mustache that physically cannot execute code.
*   **Strict Sandboxing:** If you must use a powerful engine (like Jinja2 or Twig), enable its strict Sandbox mode to disable access to underlying system variables and dangerous functions.
*   **Never Build Templates from Input:** Pass user input as *data variables* into an existing template file. Never concatenate user input directly into the *structure* of the template string before rendering.
