# CSRF on GraphQL Endpoints

Traditionally, CSRF attacks force a victim's browser to send a `POST` request with form data to a vulnerable server. 

GraphQL APIs usually expect data in JSON format, which traditionally makes them immune to simple CSRF attacks (because HTML forms can't send pure JSON without a preflight CORS check). 

However, many GraphQL servers are configured to be too flexible, reopening the CSRF vulnerability.

**The Flaw (Accepting GET Requests):**
Some GraphQL servers (like Apollo) allow developers to send Queries and Mutations via HTTP `GET` requests for caching purposes. The query is simply placed in the URL:
`GET /graphql?query=mutation{changeEmail(newEmail:"hacker@evil.com")}`

**The Exploit:**
If the server allows Mutations via `GET`, CSRF is trivial.
The hacker creates a malicious website and inserts an invisible image:
`<img src="https://bank.com/graphql?query=mutation{transferMoney(to:hacker,amount:1000)}">`

When the victim visits the hacker's site, their browser tries to load the "image". It sends a `GET` request to the bank, including the victim's session cookies. The GraphQL server receives the request, ignores that it came from an `<img>` tag, and executes the money transfer mutation.

**Where to Look (Golden Points):**
*   **Method Fuzzing:** Always take a working GraphQL `POST` mutation, convert it to a URL parameter, and send it as a `GET` request. If the server executes the mutation, it is completely vulnerable to simple HTML-based CSRF attacks.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
