# Queries vs. Mutations

To hack GraphQL effectively, you must understand its two primary operations. They mirror the concepts of GET and POST in traditional REST APIs.

**1. Queries (Reading Data):**
A `query` is used exclusively for fetching data. It should not change anything on the server. It is the equivalent of a `GET` request. 
Hackers look at Queries to find BOLA/IDOR vulnerabilities (accessing other users' data) or Information Disclosure (finding hidden fields like `socialSecurityNumber`).

**2. Mutations (Modifying Data):**
A `mutation` is used to change data on the server (creating, updating, or deleting). It is the equivalent of a `POST`, `PUT`, or `DELETE` request.
*Example:* `mutation { updateProfile(userId: 5, email: "hacker@evil.com") { success } }`
Hackers focus intensely on Mutations to find BFLA vulnerabilities (can a normal user execute an Admin mutation?) or Mass Assignment (can I add unauthorized fields to the mutation input?).

**Where to Look (Golden Points):**
*   **Mutations are High Impact:** While reading data (Queries) is bad, changing data (Mutations) is catastrophic. Always prioritize analyzing the Mutations in a schema. Look for poorly secured mutations like `deleteUser`, `updateRole`, or `createAdmin`.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
