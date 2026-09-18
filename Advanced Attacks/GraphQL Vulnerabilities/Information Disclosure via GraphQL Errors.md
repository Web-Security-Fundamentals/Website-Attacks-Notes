# Information Disclosure via GraphQL Errors

GraphQL is inherently very strict about data types. If a query expects an integer and you give it a string, GraphQL will automatically generate an error before the developer's custom code even runs.

Because GraphQL tries to be helpful to developers, these default error messages are incredibly verbose and often leak sensitive internal information.

**The Flaw:**
If a hacker intentionally sends a malformed query, a bad syntax, or a field that doesn't exist, the server will reply with an error block.

If not properly masked in production, these errors can reveal:
1.  **Stack Traces:** Revealing the underlying programming language (e.g., NodeJS, Python) and file paths on the server.
2.  **Database Errors:** If a query causes a database failure, the error might dump the raw SQL query, revealing table names and column structures.
3.  **Suggestion Leaks:** If you ask for a field named `passwrd`, GraphQL might helpfully reply: `"Cannot query field 'passwrd'. Did you mean 'passwordHash' or 'passwordResetToken'?"`

**Where to Look (Golden Points):**
*   **Fuzz the Types:** Change integer arguments to massive strings. Add special characters to field names. Ask for fields that don't exist. Your goal is to trigger an internal exception and read the "errors" array in the JSON response to see what secrets the server spills.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
