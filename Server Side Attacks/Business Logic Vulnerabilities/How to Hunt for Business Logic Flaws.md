# How to Hunt for Business Logic Flaws

Because you can't rely on automated scanners, hunting for business logic flaws requires a specific mindset. You have to act like a QA tester who is actively trying to break the rules.

**The Methodology:**

1.  **Understand the Application (The Happy Path):**
    Before you try to break anything, use the application exactly as intended. Click every button, fill out every form, buy an item, cancel an order. Understand what the developer *wants* you to do.

2.  **Map the Workflows:**
    Write down the steps for major actions. (e.g., Transfer Money = Select Account -> Enter Amount -> Confirm -> Success).

3.  **Identify the Assumptions:**
    Ask yourself, what is the developer assuming here?
    *   "They assume I will enter a positive number."
    *   "They assume I will complete step 2 before step 3."
    *   "They assume I won't try to use the same coupon code twice."

4.  **Break the Assumptions (The Unhappy Path):**
    Now, systematically break every single assumption using an intercepting proxy (like Burp Suite).
    *   Send negative numbers, zero, and massive numbers.
    *   Skip steps in the workflow. Go straight to the success page.
    *   Drop parameters entirely. What happens if you submit the checkout request without the "total_price" parameter? Does it default to zero?
    *   Send arrays instead of strings in JSON data.

**Where to Look (Golden Points):**
*   **Follow the Money:** Always prioritize features that handle payments, discounts, refunds, or virtual currency. The impact is highest here.
*   **Edge Cases:** Focus on features that are rarely used or highly complex, like account recovery, merging accounts, or transferring ownership of data. These are less tested by developers.

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
