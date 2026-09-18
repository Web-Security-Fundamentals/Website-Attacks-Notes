# JSON/XML vs. Object Serialization

It is crucial to understand why some serialization formats are safe, and some are deadly.

**Safe Formats (Data-Only): JSON & XML**
When you serialize data into JSON (`{"name": "John", "age": 30}`) or XML (`<name>John</name>`), you are exclusively storing primitive data types (strings, numbers, booleans). 
When the server deserializes JSON, it only recreates data. It **cannot** recreate executable code, classes, or functions. 
Therefore, standard JSON and XML are immune to Insecure Deserialization RCE attacks. (Though XML is vulnerable to XXE, which is a different issue).

**Dangerous Formats (Object-Based): Java, PHP, Pickle, .NET**
These formats are designed to save the *entire state* of an object, including what class it belongs to and the logic attached to it. 
When the server deserializes these formats, it doesn't just read data; it actively instantiates complex code structures in memory and triggers lifecycle events (Magic Methods). 

Because these formats are inextricably linked to the execution of code, they are inherently dangerous to use with untrusted input.

**Where to Look (Golden Points):**
*   **The Trap:** Don't waste time trying to launch `ysoserial` or `PHPGGC` attacks against an API that only accepts standard JSON (`Content-Type: application/json`). Deserialization RCE requires an object-based serialization format.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
