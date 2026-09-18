# Preventing Insecure Deserialization

Because deserialization vulnerabilities rely on complex, obscure chains of internal application logic, trying to write a "filter" or a WAF rule to block them is almost impossible. Hackers will always find a new gadget chain.

**1. Stop Using Dangerous Formats (The Best Solution):**
The only 100% secure way to prevent this vulnerability is to stop using object serialization formats (PHP serialize, Java serialization, Python Pickle) for data that crosses the internet.
Developers should refactor the application to use pure data formats like JSON or Protocol Buffers. If you only send JSON, you cannot be hacked via deserialization.

**2. Cryptographic Signatures (The Band-Aid):**
If the application is too old or massive to rewrite, the developer MUST implement digital signatures (HMAC).
Before the server sends the serialized string to the user's cookie, it calculates a cryptographic signature using a secret key and attaches it to the string.
When the user sends it back, the server recalculates the signature *before* running `unserialize()`. 
If a hacker tampers with a single character of the payload, the signature will be invalid, and the server will instantly reject it without executing the dangerous `unserialize()` function.

**Where to Look (Golden Points):**
*   **As a Tester:** If you see a serialized object (like `O:4:"User"...`), look at the end of it. Does it have a long, random hash attached to it (e.g., `...|mac=8f14e45f...`)? If so, the developer has implemented a signature. You must either find the secret key to forge the signature, or the vulnerability is unexploitable.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
