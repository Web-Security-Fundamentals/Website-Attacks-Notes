# Handling Unexpected Input

Business logic flaws often thrive on inputs that are technically valid, but logically absurd. Developers often program for the "happy path" (how normal users will behave) and forget to write rules for the bizarre things hackers will try.

**1. Negative Numbers:**
What happens if you transfer `-500` dollars from your savings to your checking account? 
If the logic is `Checking = Checking + TransferAmount` and `Savings = Savings - TransferAmount`, a negative number reverses the math. Your checking goes down by 500, but your savings goes *up* by 500. If you do this with a dummy account, you can generate infinite money.

**2. Extreme Quantities:**
What happens if you add 99,999,999 items to your cart? Sometimes this causes an "Integer Overflow." The total price gets so large that it exceeds the maximum number the computer's memory can hold, causing it to wrap around to a negative number. Suddenly, the store owes you money.

**3. Arrays instead of Strings:**
If an API expects `{"email": "test@test.com"}`, what happens if you send `{"email": ["test@test.com", "admin@test.com"]}`? Sometimes this confuses the logic into sending password reset links to multiple people, or bypassing validation checks.

**Where to Look (Golden Points):**
*   **Any Numerical Input:** Always test negative numbers, decimals, zero, and impossibly massive numbers.
*   **Data Types:** Use a proxy to change standard text fields into JSON arrays or objects and see if the backend logic throws a weird error or behaves unexpectedly.

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
