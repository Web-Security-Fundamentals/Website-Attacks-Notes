# Hunting for Hidden GraphQL Endpoints

Developers know that putting an API at `/graphql` is an invitation for hackers to run Introspection queries. Often, they will try to hide the endpoint by putting it at a custom URL or burying it behind an API gateway.

**How Hackers Find Them:**

1.  **Passive Observation:** The easiest way. Just use the website normally while proxying traffic through Burp Suite. Look for any `POST` request where the body contains the word `query` or `mutation`, or look for JSON payloads containing `{"query": "..."}`.
2.  **Fuzzing Common Paths:** Hackers use tools (like Ffuf or Nuclei) to rapidly check common variations:
    *   `/api/graphql`
    *   `/v1/graphql`
    *   `/graphql/console` (Often exposes a visual IDE like GraphiQL)
    *   `/altair` or `/playground`
3.  **Forcing Errors (The Universal Tell):**
    If a hacker suspects an endpoint is GraphQL but it's returning a 404, they will send a `POST` request with a universal GraphQL error trigger, like `{"query": "{"}`.
    If the endpoint is a hidden GraphQL server, it will almost always respond with a very specific error format, even if Introspection is disabled:
    `{"errors":[{"message":"Syntax Error: Expected Name, found <EOF>"}]}`
    Once the hacker sees that specific error structure, they know they've found the hidden endpoint.

**Where to Look (Golden Points):**
*   **JavaScript Files:** As with REST APIs, the frontend must know where the backend is. Search the main JavaScript bundle files for the string `query {` or `graphql`. The endpoint URL will be right next to it in the code.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
