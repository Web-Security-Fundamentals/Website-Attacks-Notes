# Business Logic Denial of Service (DoS)

Most people think of Denial of Service (DoS) as thousands of hacked computers flooding a website with traffic until it crashes. 

But a Business Logic DoS allows a single hacker, making a single request, to completely crash a system or lock out users by exploiting the rules of the application.

**1. Resource Exhaustion via Logic:**
Imagine an e-commerce site that lets you upload an image to print on a custom t-shirt. The server resizes the image. If a hacker uploads a small 10KB file, but edits the metadata to tell the server the image is 50,000 x 50,000 pixels, the server will try to allocate gigabytes of RAM to process it, instantly crashing the server.

**2. Logical Lockouts:**
Imagine a bank that locks your account for 24 hours if you enter the wrong password 3 times. A hacker can write a simple script to intentionally enter the wrong password 3 times for *every single username on the platform*. The hacker didn't break any servers, but they logically locked every single customer out of the bank.

**3. Infinite Loops:**
If an application allows users to set up forwarding rules (e.g., User A forwards messages to User B), a hacker might set User B to forward back to User A. When a message is sent, it bounces back and forth infinitely, consuming all server CPU until it crashes.

**Where to Look (Golden Points):**
*   **File Uploads & Processing:** Anything that forces the server to do heavy lifting (resizing images, parsing massive XML/CSV files, generating large PDFs).
*   **Account Lockout Mechanisms:** Test if you can intentionally lock out an account you don't own by abusing security features.

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
