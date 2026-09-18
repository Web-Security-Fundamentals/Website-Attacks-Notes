# Query Depth (Nested Query) Attacks

Because GraphQL data is organized like a web of relationships (a graph), objects often link back to each other. 
For example: A `User` has `Posts`. A `Post` has an `Author` (which is a User). 

This allows for circular relationships. If a server doesn't restrict how deep a query can go, a hacker can exploit this to cause a massive Denial of Service (DoS) attack.

**The Exploit:**
The hacker crafts a deeply nested, circular query:

```graphql
query {
  author(id: 1) {
    posts {
      author {
        posts {
          author {
            posts {
              # ... repeat 10,000 times
            }
          }
        }
      }
    }
  }
}
```

**The Impact:**
The server tries to resolve this query. For every author, it finds all their posts. For every post, it looks up the author again. The database queries multiply exponentially. 
Within milliseconds, this single, tiny HTTP request forces the backend server to execute millions of database lookups, exhausting all its memory and CPU, instantly crashing the server.

**Where to Look (Golden Points):**
*   **Circular Relationships:** Analyze the schema for objects that reference each other (e.g., Users and Groups, Products and Categories, Comments and Authors). Construct a nested query 50 levels deep and see if the server processes it or rejects it for being too complex.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
