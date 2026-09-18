# Cursor Spoofing

Cursor spoofing is an advanced UI redressing technique used to make clickjacking even more deceptive. 

If a hacker puts an invisible iframe over a page, sometimes the victim's mouse cursor changes (e.g., from an arrow to a pointing hand) when they hover over the invisible button. This might make the victim suspicious.

**The Exploit:**
To fix this, the hacker uses CSS and JavaScript to spoof the cursor.
1.  They hide the real mouse cursor completely using CSS: `cursor: none;`.
2.  They create a fake cursor (an image of a normal mouse arrow) and use JavaScript to make it follow the user's real mouse movements on the screen.
3.  However, they program the fake cursor to be slightly offset from the real (invisible) cursor. 

The victim looks at the fake cursor and thinks they are clicking on the "Play Game" button. But in reality, their true, invisible mouse cursor is hovering inches away, directly over the invisible "Transfer Money" button in the iframe.

**Where to Look (Golden Points):**
*   **The Illusion of Control:** This technique highlights that you cannot trust the UI. Clickjacking defenses must be implemented at the protocol level (HTTP headers) because the visual layer of a web browser is incredibly easy to manipulate and spoof.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
