# Privilege Escalation via Deserialization

The simplest form of Insecure Deserialization doesn't involve executing code; it just involves manipulating the data inside the object before the server rebuilds it.

**The Exploit:**
Imagine a website uses a serialized PHP object in a cookie to remember who you are.
Your cookie looks like this (Base64 decoded):
`O:4:"User":2:{s:8:"username";s:4:"John";s:7:"isAdmin";b:0;}`
*(This translates to: Object 'User', username is 'John', isAdmin is boolean 'false/0')*

1. The hacker intercepts their own cookie.
2. They realize they can just change the text. They modify the string to:
   `O:4:"User":2:{s:8:"username";s:4:"John";s:7:"isAdmin";b:1;}`
   *(Changing the boolean to 'true/1')*
3. They send the modified cookie back to the server.
4. The server runs the `unserialize()` function on the text. It rebuilds the `User` object in its memory, but because of the hacker's tampering, the new object in RAM has `isAdmin = true`.
5. The hacker now has full administrator access.

**Where to Look (Golden Points):**
*   **Tampering with State:** Decode cookies and hidden fields. If you see a serialized object containing user roles, IDs, or price data, change the values, re-encode it, and send it back. If the application logic changes, you have a critical flaw.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
