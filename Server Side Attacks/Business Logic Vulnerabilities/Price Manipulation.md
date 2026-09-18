# Price Manipulation

Price manipulation is the holy grail of e-commerce hacking. It occurs when a website trusts the user's browser to tell the server how much an item costs, instead of looking up the price securely in the backend database.

**The Flawed Logic:**
You are buying a laptop on a website. You click "Add to Cart". The website's frontend code sends a request to the server:
`POST /cart/add`
`{"product_id": 105, "quantity": 1, "price": 1200.00}`

The developer assumes that because the website set the price to `$1200.00` on the screen, that's what the browser will send.

**The Exploit:**
A hacker intercepts the request using a proxy before it leaves their computer. They change it to:
`POST /cart/add`
`{"product_id": 105, "quantity": 1, "price": 1.00}`

If the server is lazy and simply takes the `price` parameter from the request and adds it to the database cart, the hacker just bought a laptop for a dollar.

**Where to Look (Golden Points):**
*   **Hidden Form Fields:** Right-click and inspect e-commerce pages. Look for `<input type="hidden" name="price" value="10.99">`. If the price is submitted along with the form, it is highly likely you can tamper with it.
*   **JSON API Requests:** Intercept the traffic when adding items to a cart, calculating shipping, or applying discounts. Try modifying any number that looks related to money.

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
