# The Mismatch Caching Rules

The entire vulnerability hinges on a simple miscommunication between the Cache (the bouncer) and the Backend Server (the bartender).

**The Setup:**
The Cache is programmed with a simple rule: "If the URL ends in `.jpg`, save it."
The Backend Server is programmed to be flexible. If it receives a weird URL, it tries to ignore the weird part and just serve the main page.

**The Exploit:**
1. A hacker wants to steal a victim's private messages. The real URL is `https://site.com/messages`.
2. The hacker crafts a malicious link and sends it to the victim:
   `https://site.com/messages/nonexistent.jpg`
3. The victim clicks the link.
4. **The Cache's View:** The Cache looks at the URL. It says, "Ah, it ends in `.jpg`! I'm supposed to save images. I'll let the request pass to the backend, and whatever comes back, I will save a public copy of it."
5. **The Backend's View:** The Backend receives `/messages/nonexistent.jpg`. It ignores the `/nonexistent.jpg` part because it doesn't exist, and simply loads the victim's private `/messages` page.
6. The Backend sends the private HTML page back.
7. **The Catastrophe:** The Cache receives the private HTML page. Because the URL originally ended in `.jpg`, the Cache blindly assumes it's an image. It saves a copy of the victim's private messages under the URL `/messages/nonexistent.jpg`.
8. The hacker now visits that exact same `.jpg` URL. The cache proudly serves them the saved copy of the victim's private messages!

**Where to Look (Golden Points):**
*   **Path Flexibility:** The key to this attack is finding pages that ignore garbage appended to the end of the URL. If `/profile` works, does `/profile/test` still load the profile? Does `/profile/test.css` still load the profile? If yes, the site is ripe for deception.

<br>

# Prevention / Mitigation
*   **Strict Path Routing:** Ensure the backend application returns a strict `404 Not Found` for invalid paths (like `/profile/fake.css`) instead of silently ignoring the extension and loading the page.
*   **Cache Based on Content-Type:** Configure the CDN or proxy to only cache responses if the `Content-Type` header matches the expected static file type (e.g., only cache if it's actually `text/css`, regardless of the URL extension).
*   **Use Cache-Control:** Ensure the backend explicitly sends `Cache-Control: private, no-store` headers on all pages containing sensitive, authenticated user data.
