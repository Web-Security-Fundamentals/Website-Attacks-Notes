# Multi-Step Clickjacking

A simple clickjacking attack involves tricking the user into making one click (e.g., "Like this page"). 

But what if the target action requires multiple steps? For example, deleting an account usually requires clicking "Settings," then "Delete Account," and finally a "Are you sure?" confirmation popup.

Hackers achieve this through multi-step clickjacking, which requires precise timing and psychological manipulation.

**The Exploit:**
The hacker builds a game, like "Click the moving targets!"
1.  **Target 1:** The hacker positions the invisible iframe so the "Settings" button is directly under Target 1. The user clicks it. The iframe loads the settings page.
2.  **Target 2:** The hacker knows it takes about 1 second for the settings page to load. Target 2 appears. The hacker has carefully aligned the invisible iframe so the "Delete Account" button is perfectly underneath Target 2. The user clicks it.
3.  **Target 3:** The confirmation popup appears in the invisible iframe. Target 3 appears right over the invisible "Yes, I'm sure" button. The user clicks it, completing the attack.

**Where to Look (Golden Points):**
*   **Complex Workflows:** Don't write off a vulnerability just because it requires two clicks. Hackers are incredibly creative at building bait sites (like whack-a-mole games or fake CAPTCHAs) that force users to click in precise sequences across an invisible iframe.

<br>

# Prevention / Mitigation
*   **Content Security Policy (CSP) frame-ancestors:** This is the modern, definitive defense. Implement a CSP header like `Content-Security-Policy: frame-ancestors 'none';` to completely prevent any other website from loading your application inside an iframe.
*   **The X-Frame-Options Header:** For older browsers that don't support CSP, deploy the `X-Frame-Options: DENY` or `SAMEORIGIN` header.
*   **Defense in Depth:** While Frame-Busting JavaScript exists, it is largely obsolete and easily bypassed by modern attackers. Rely entirely on HTTP response headers (CSP and X-Frame-Options) for reliable protection.
