# Inventory and Stock Logic Flaws

E-commerce websites have to carefully manage their inventory so they don't sell items they don't actually have. This logic is surprisingly difficult to get right and highly vulnerable to abuse.

**The Flawed Logic:**
When you add an item to your cart, the website temporarily reserves it so no one else can buy it while you check out. It deducts 1 from the available stock. If you don't buy it within 15 minutes, it returns the item to the stock.

**The Exploit:**
A hacker writes a script to add every single item in the store's inventory to hundreds of fake shopping carts. 
The website reserves all the items. The stock drops to zero. 

To the public, the entire store is "Sold Out." The hacker didn't buy anything, but they completely crippled the business, potentially holding the inventory hostage during a major sale (like Black Friday).

**Another Variant:**
What happens if you have 1 item left in stock, but you add it to your cart from two different browsers at the exact same time? Or what happens if you add an item to your cart, wait for the price to drop during a flash sale, and then checkout days later using the old cart session?

**Where to Look (Golden Points):**
*   **Limited Stock Items:** Find an item with low stock. Try adding more to your cart than they actually have. 
*   **Cart Persistence:** Add an item, wait a day, change the price of the item on the live site (if you control the store in a test environment) and see how your old cart handles the checkout.

<br>

# Prevention / Mitigation
*   **Document Assumptions:** Logic flaws occur when developers assume users will follow a specific path. Explicitly document all assumptions (e.g., "The user will check out before applying the coupon") and test what happens when those assumptions are violated.
*   **Enforce Strict State Machines:** Implement rigid workflows on the backend. If a transaction requires steps A, B, and C, the server must verify that step B cannot be accessed unless step A was successfully completed.
*   **Server-Side Validation:** Never trust the client. Prices, quantities, and discounts must be calculated and strictly enforced on the backend server, entirely ignoring whatever values the frontend sends.
