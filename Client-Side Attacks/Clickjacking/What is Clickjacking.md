# What is Clickjacking?

Clickjacking (also known as UI redressing) is a deceptive attack where a hacker tricks you into clicking on something you didn't intend to click on.

It’s the digital equivalent of a magician’s sleight of hand. The hacker puts a transparent, invisible layer over a normal-looking website. You think you are clicking a button on the visible website, but you are actually clicking a hidden button on the invisible layer underneath.

**How it works:**
1.  **The Target:** Let's say your bank has a "Transfer $1000 to Hacker" button on a specific page.
2.  **The Trap:** The hacker creates a fun, innocent-looking website, like a game that says "Click the button to win an iPad!"
3.  **The Invisible Layer:** The hacker uses an HTML `<iframe>` to load your bank's website directly on top of their game.
4.  **The Transparency Trick:** The hacker uses CSS styling (`opacity: 0.0`) to make the bank iframe completely invisible. They carefully position the invisible "Transfer" button directly over the visible "Win iPad" button.
5.  **The Click:** You visit the game, you click "Win iPad," but because the bank site is layered on top, your click actually registers on the bank's "Transfer" button.

Because you were already logged into your bank in another tab, the browser automatically sends your session cookies, and the bank processes the transfer thinking you intended to do it.

**Where to Look (Golden Points):**
*   **High-Value Actions:** Clickjacking is only useful if it makes the user perform a significant action. Look for buttons that delete accounts, transfer money, change passwords, or grant permissions (like "Authorize this App").

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
