# Broken Object Level Authorization (BOLA / IDOR)

BOLA (formerly known as Insecure Direct Object Reference, or IDOR) is the #1 most common and most devastating vulnerability in APIs today. 

It happens when an API endpoint uses an ID to look up an object, but forgets to check if the person asking actually owns that object.

**The Flaw:**
You open a banking app and view your receipt. The app makes this API call:
`GET /api/v1/receipts/8054`

The server looks at the request and says, "Okay, here is receipt 8054." It returns your data.

**The Exploit:**
A hacker intercepts the request and changes the ID number by one digit:
`GET /api/v1/receipts/8055`

If the server suffers from BOLA, it doesn't check if receipt 8055 belongs to the hacker. It simply fetches the data for receipt 8055 from the database and returns it. 
The hacker writes a script to iterate through IDs from 1 to 1,000,000, and downloads every single user's receipt on the platform.

**Where to Look (Golden Points):**
*   **Any ID in the URL or JSON:** Look for parameters like `user_id`, `order_no`, `account_id`, `doc_id`. If it's a predictable number (like 1234), it's a massive target.
*   **The UUID Illusion:** Even if the ID is a long, unguessable string (like `5f4dcc3b5aa765d61d8327deb882cf99`), if you can find someone else's ID, try plugging it into your request. If it works, it's still BOLA.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
