# Bypassing Rate Limiting with Aliases

GraphQL was designed to let clients fetch multiple pieces of data in a single request to save bandwidth. Hackers abuse this efficiency to bypass security controls like rate limiting or brute-force protections.

**The Feature (Aliases):**
Aliases allow you to ask for the exact same piece of data multiple times in the same query, giving each result a different name so they don't overwrite each other.

**The Exploit (Brute-Forcing):**
Imagine an API has a query to check a 4-digit MFA PIN: `verifyPin(code: 1234)`.
If you try this 100 times, a firewall might block your IP for making too many requests.

With GraphQL Aliases, you don't make 100 requests. You make **one** request, but ask the server to do the check 100 times simultaneously:

```graphql
query {
  attempt1: verifyPin(code: 0000)
  attempt2: verifyPin(code: 0001)
  attempt3: verifyPin(code: 0002)
  # ... continue to attempt 9999
}
```

The WAF sees a single HTTP request and allows it. The GraphQL server receives the single request, processes all 10,000 PIN checks internally in a fraction of a second, and returns a massive JSON object showing which one succeeded. The hacker bypassed the rate limit entirely.

**Where to Look (Golden Points):**
*   **Authentication & Lookups:** Look for queries that require guessing, like checking if a username is taken, verifying discount codes, or brute-forcing OTPs (One Time Passwords). Batch them together using aliases.

<br>

# Prevention / Mitigation
*   **Disable Introspection in Production:** Ensure introspection queries are turned off so attackers cannot automatically map out your entire API schema.
*   **Implement Query Depth Limiting:** Prevent DoS attacks by restricting how deep a nested query can go (e.g., maximum depth of 5 levels).
*   **Object-Level Authorization:** Do not rely on GraphQL's structure for security. Ensure that the resolver functions themselves check if the logged-in user actually has permission to view or modify the requested data (preventing IDOR/BOLA).
