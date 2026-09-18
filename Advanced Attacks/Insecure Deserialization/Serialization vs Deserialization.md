# Serialization vs. Deserialization

To understand this complex vulnerability, you have to understand how computers save and send complex data.

Imagine you have a complex object in a video game: a `Player` object. It has a name ("John"), an HP level (100), and an inventory (a sword and a shield). 
This object is alive in the computer's RAM. But you can't send raw RAM over the internet, and you can't easily save raw RAM to a hard drive.

**Serialization:**
This is the process of taking that complex, living `Player` object in RAM and squishing it down into a flat, simple string of text or binary data (like packing a complex Lego castle into a flat box). 
The flat string might look like this: `O:6:"Player":3:{s:4:"name";s:4:"John";s:2:"hp";i:100;}`

**Deserialization:**
This is the reverse process. The server receives that flat string of text from the internet, reads it, and magically re-builds the living, breathing `Player` object back into the computer's RAM (unpacking the box and perfectly rebuilding the Lego castle).

**Where to Look (Golden Points):**
*   **Data in Transit:** Look at the data your browser sends to the server in cookies or hidden form fields. If you see JSON, that's safe. If you see weird, base64-encoded strings that start with specific patterns (like `rO0AB` for Java or `O:` for PHP), the site is using complex serialization.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
