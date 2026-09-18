# GraphQL vs. REST APIs

To understand how to hack GraphQL, you must understand why it was created to replace traditional REST APIs.

**The Old Way (REST):**
In a REST API, there are multiple different endpoints (URLs) for different pieces of data.
*   To get user info: `GET /api/users/1`
*   To get their posts: `GET /api/users/1/posts`
*   To get their friends: `GET /api/users/1/friends`
If an app wants to load a profile page, it has to make three separate trips to the server, which is slow. Also, the server decides exactly what data to send back.

**The New Way (GraphQL):**
GraphQL operates through a **single endpoint** (usually `POST /graphql`).
Instead of the server deciding what data to return, the *client* (the web browser or mobile app) sends a highly specific, nested query asking for exactly what it wants, all in one trip.

The client sends a query like this:
```graphql
query {
  user(id: 1) {
    name
    posts { title }
    friends { name }
  }
}
```
The server responds with a JSON object shaped exactly like the query.

**Where to Look (Golden Points):**
*   **The Single Endpoint:** You don't have to hunt for hidden URLs in GraphQL. Everything goes to `/graphql`, `/api/graphql`, or `/v1/graphql`. Your job is no longer finding endpoints; it's finding hidden *queries* and *mutations* inside that single endpoint.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
