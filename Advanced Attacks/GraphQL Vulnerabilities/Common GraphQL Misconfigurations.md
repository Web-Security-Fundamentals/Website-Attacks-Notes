# Common GraphQL Misconfigurations

GraphQL is a powerful tool, but it shifts a massive amount of security responsibility from the framework to the developer. Because it's complex, misconfigurations in production are rampant.

**1. Introspection Left Enabled in Production:**
This is the cardinal sin. Leaving introspection on is like handing a burglar the blueprints to the bank vault. It should always be disabled in production environments.

**2. GraphiQL / Playground Exposed:**
Developers use visual tools (like Apollo Playground or GraphiQL) to test their queries during development. These tools provide a beautiful UI to interact with the API. Developers frequently forget to remove these tools before launching the site, giving hackers a comfortable, auto-completing interface to hack the API.

**3. Lack of Depth/Complexity Limits:**
As discussed in query depth attacks, if the server doesn't have a hard limit on how complex a query can be, it is trivial to take the server offline with a DoS attack.

**4. Batching Enabled:**
GraphQL allows clients to send an array of queries in a single HTTP request (Batching) to save time. If a server allows batching without strict rate limits on the *internal* queries, it allows massive brute-force attacks (similar to Aliases).

**Where to Look (Golden Points):**
*   **The Checklist:** When you find a GraphQL endpoint, your first four steps are always: 1) Try Introspection, 2) Look for `/playground`, 3) Send a deeply nested query to test DoS, 4) Send an array of queries to test Batching.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
