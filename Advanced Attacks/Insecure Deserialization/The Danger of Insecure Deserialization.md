# The Danger of Insecure Deserialization

Deserialization becomes a critical vulnerability when a developer blindly trusts the serialized data sent by a user.

The developer thinks: "I serialized a safe `Player` object, sent it to the user's cookie, and now I'm deserializing it when they return. It's safe."

**The Flaw:**
The developer forgets that hackers can intercept and change the flat string of text *before* sending it back to be deserialized.

Insecure Deserialization is basically tricking the server into building a bomb instead of a Lego castle. 

When the server blindly runs the deserialization process on the hacker's modified string, it doesn't just recreate data; it often automatically triggers internal functions and behaviors associated with the object it's trying to build. If the hacker crafts the string perfectly, they can force the server to execute malicious code during the rebuilding process.

**Where to Look (Golden Points):**
*   **The Trust Assumption:** Any time a server accepts a complex serialized object from the public internet (via APIs, cookies, or parameters) and immediately rebuilds it in memory without cryptographic verification, it is fundamentally vulnerable.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
