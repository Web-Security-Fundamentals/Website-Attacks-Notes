# Excessive Data Exposure

Excessive Data Exposure happens when a developer is lazy and decides to just send the *entire* database record to the frontend, relying on the user's browser to filter out the sensitive parts.

**The Flaw:**
Imagine you are playing a multiplayer game. You click on another player to see their name and level.
The API sends a request: `GET /api/players/99`

The developer wrote a simple database query: `SELECT * FROM players WHERE id=99`. 
The API takes that entire row of data and sends it back as JSON:
```json
{
  "name": "DragonSlayer",
  "level": 45,
  "email": "player@test.com",
  "password_hash": "a1b2c3d4",
  "home_address": "123 Main St",
  "is_banned": false
}
```

The game's frontend code (the UI) only looks at the `name` and `level` fields and draws them on the screen. It silently ignores the email, password hash, and address.

**The Exploit:**
To a normal player, the game looks completely secure. But a hacker doesn't look at the screen; they look at the raw network traffic using a proxy. They instantly see all the hidden, sensitive data that the API foolishly returned.

**Where to Look (Golden Points):**
*   **JSON Responses:** Intercept every API request and carefully read the JSON response. Look for data that is being returned by the server, but is *not* being displayed anywhere on the website's screen.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
