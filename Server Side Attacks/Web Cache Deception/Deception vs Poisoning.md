# Deception vs Poisoning

These two vulnerabilities sound identical and target the same infrastructure, but the mechanics and the victims are completely reversed.

**Web Cache Poisoning:**
*   **Goal:** The hacker wants to inject a virus (usually XSS) into the cache so that *everyone else* gets infected.
*   **Mechanic:** The hacker sends a malicious request (like injecting a poisoned Host header). The server reflects the malicious payload. The cache saves the *hacker's malicious payload* on a public page. When legitimate victims visit the page, they download the hacker's payload.
*   **Victim:** The general public.

**Web Cache Deception:**
*   **Goal:** The hacker wants to steal private data (account details, API keys) from a specific user.
*   **Mechanic:** The hacker sends a link to the victim. The victim clicks it. The cache saves the *victim's private data* onto a public, cacheable URL. The hacker then visits the URL to read the victim's data.
*   **Victim:** The specific user who clicked the link.

**Where to Look (Golden Points):**
*   **The Flow:** In Poisoning, YOU send the payload and the victim downloads it. In Deception, the VICTIM sends the payload (by clicking your link) and YOU download their data.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
