# GraphQL Introspection

Introspection is a built-in feature of GraphQL that is an absolute goldmine for hackers. 

Because GraphQL allows the client to ask for specific data, the client needs to know what data is actually available. Introspection is a special query you can send to the server that says: *"Tell me everything you are capable of doing."*

**The Exploit:**
By sending a massive, standardized Introspection Query (which you can easily find online or generate with tools like Burp Suite), the server will respond with the entire "Schema."

The Schema is a comprehensive blueprint of the API. It reveals:
1. Every single Query you can make (reading data).
2. Every single Mutation you can perform (modifying data).
3. The names of all objects, fields, and arguments (e.g., it will reveal there is a `User` object, and it has a field called `passwordHash` or `isAdmin`).

**The Danger:**
Developers often create secret mutations (like `deleteDatabase` or `promoteToAdmin`) meant only for internal tools. In a REST API, finding that secret URL is hard. In GraphQL, if Introspection is left on in production, the server literally hands the hacker a map pointing directly to the secret mutation.

**Where to Look (Golden Points):**
*   **The First Step:** The very first thing you do when you find a `/graphql` endpoint is send an Introspection query. If it works, you load the schema into a visualizer (like GraphQL Voyager) and you instantly have a complete map of the entire attack surface.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
