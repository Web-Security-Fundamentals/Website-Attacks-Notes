# Bypassing Workflow Constraints

Many web applications rely on a multi-step workflow. You must complete Step A, then Step B, then Step C.

A common logic flaw happens when the server doesn't strictly verify that you completed the previous step before letting you access the next one. It relies entirely on the UI to guide you.

**The Flawed E-Commerce Workflow:**
1.  **Cart:** Add items. (`/cart`)
2.  **Shipping:** Enter address. (`/checkout/shipping`)
3.  **Payment:** Enter credit card and pay. (`/checkout/pay`)
4.  **Confirmation:** Order is finalized and shipped. (`/checkout/success`)

**The Exploit:**
The hacker adds a $500 TV to their cart at Step 1.
Instead of clicking "Next" to go to Shipping and Payment, the hacker just types `site.com/checkout/success` directly into their URL bar. 

If the backend server doesn't explicitly check "Did this user actually submit a valid payment?" before processing the order on the success page, the system will finalize the order and ship the TV for free.

**Where to Look (Golden Points):**
*   **Multi-Step Forms:** Account registration, password recovery, checkout processes, and job applications.
*   **URL Forced Browsing:** While going through a multi-step process, take note of the URLs for each step. Try jumping straight to the final step or skipping the authentication/payment steps.

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
