# What is an API?

An API (Application Programming Interface) is essentially a website built for computers instead of humans. 

When a human visits a website, they get back HTML, CSS, and images—things that look pretty on a screen. 
When a mobile app or another server visits an API, it just gets raw data (usually in JSON or XML format). 

For example, a weather app on your phone doesn't load the weather channel's full website. It secretly sends a request to the weather API: `GET /api/v1/weather?city=London`. The API responds with just the data: `{"temp": 15, "condition": "rain"}`.

Because APIs are meant for machines, developers often mistakenly assume humans won't be able to "see" or interact with them. As a result, they frequently forget to put the same security controls on their APIs that they put on their main websites.

**Where to Look (Golden Points):**
*   **The Mobile App:** The absolute best way to find a company's API is to download their mobile app, route the traffic through a proxy like Burp Suite, and watch how the app talks to the server.
*   **Single Page Applications (SPAs):** Modern websites built with React or Vue don't load new HTML pages when you click things. They load a blank shell once, and then heavily rely on hidden API calls in the background to fetch data.

<br>

# Prevention / Mitigation
*   **Implement Rate Limiting:** Aggressively limit the number of requests a single IP or API token can make within a specific timeframe to slow down automated enumeration and brute-force attacks.
*   **Enforce Strict Schema Validation:** The API gateway should strictly validate every incoming request against a defined schema (like OpenAPI/Swagger), rejecting any unexpected parameters or malformed data types before they reach the backend application.
*   **Object-Level Authorization (BOLA/IDOR):** Ensure that every single API endpoint that accesses a resource explicitly verifies that the currently authenticated user actually owns or has permission to view that specific resource ID.
