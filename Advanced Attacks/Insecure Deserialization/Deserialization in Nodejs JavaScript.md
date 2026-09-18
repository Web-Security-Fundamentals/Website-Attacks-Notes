# Deserialization in Node.js (JavaScript)

JavaScript natively uses JSON, which is perfectly safe for serialization because it only stores data, not executable code. 

However, developers sometimes need to serialize complex JavaScript functions or regular expressions, which JSON cannot do. To solve this, they install third-party NPM packages, the most famous being `node-serialize`.

**The Flaw (node-serialize):**
The `node-serialize` library introduced a feature allowing developers to serialize raw JavaScript functions. 

When deserializing, the library uses the dangerous `eval()` function under the hood to recreate the function in memory. 

**The Exploit (IIFE):**
A hacker intercepts the serialized JSON object. They add a malicious JavaScript function, but they use a trick called an IIFE (Immediately Invoked Function Expression) by adding `()` to the end of it.

```json
{
  "username": "John",
  "rce": "_$$ND_FUNC$$_function(){ require('child_process').exec('cat /etc/passwd'); }() "
}
```

When the Node.js server uses the library's `unserialize()` method, it reads the hacker's string. The `_$$ND_FUNC$$_` tag tells the library, "This is a function, run `eval()` on it." 
Because the hacker added `()` at the end, the moment `eval()` recreates the function, it immediately executes it, running the system command and compromising the server.

**Where to Look (Golden Points):**
*   **Node-Serialize Signatures:** Look for JSON objects that contain the highly distinct string `_$$ND_FUNC$$_`. If you see that, you have guaranteed Remote Code Execution.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
