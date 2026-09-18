# IDOR / BOLA in GraphQL

Because GraphQL consolidates everything into a single endpoint, authorization checks (verifying if a user is allowed to see data) become incredibly complex for developers to implement correctly.

In REST, a developer can just put an authorization check on the `/api/receipts` URL.
In GraphQL, the authorization must be applied at the *field level* or the *resolver level*. If a developer forgets to secure a single field, it's vulnerable.

**The Exploit:**
A hacker looks at the schema and finds a query to fetch a user profile:
```graphql
query {
  user(id: 77) {
    name
    email
    privateMessages { body }
  }
}
```

The developer might have correctly secured the `user` lookup (ensuring you can't view user 77 if you are user 78). But what if the hacker queries a *different* root object that links to the user?

```graphql
query {
  product(id: 1) {
    reviews {
      author {
        id
        privateMessages { body }
      }
    }
  }
}
```
The developer might have allowed anyone to view a product and its reviews, but forgot to implement an authorization check on the `privateMessages` field when accessed *through* the review author. The hacker bypasses the main security check and steals the messages.

**Where to Look (Golden Points):**
*   **Deep Relationships:** IDOR in GraphQL rarely happens at the top level (the root queries). It happens deep in the nested relationships. Try fetching sensitive data by navigating through public objects (like Products -> Reviews -> Users -> Private Data).

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
