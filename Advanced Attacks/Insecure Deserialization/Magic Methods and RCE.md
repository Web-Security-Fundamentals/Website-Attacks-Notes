# Magic Methods and RCE

Privilege escalation is bad, but achieving Remote Code Execution (RCE) is the ultimate goal of deserialization. This is done by abusing "Magic Methods."

In object-oriented programming (like PHP, Java, Python), classes have special functions called Magic Methods (e.g., `__wakeup()`, `__destruct()`, `readObject()`). 

These methods are "magic" because the developer doesn't explicitly call them. The programming language automatically executes them at specific times—specifically, the moment an object is deserialized (woken up) or destroyed (removed from RAM).

**The Exploit (Property Oriented Programming - POP):**
1.  The hacker searches the application's source code for a class that has a dangerous Magic Method. For example, a `Logger` class that automatically deletes a file when it's destroyed: `__destruct() { delete_file($this->filename); }`
2.  The hacker creates a malicious serialized string representing a `Logger` object, and sets the filename property to `/etc/passwd`.
3.  The hacker sends this string to the server.
4.  The server deserializes the string, creating the `Logger` object in memory. 
5.  When the script finishes, the server destroys the `Logger` object to free up RAM.
6.  The destruction automatically triggers the `__destruct()` magic method. The method executes with the hacker's injected data, deleting the server's password file!

**Where to Look (Golden Points):**
*   **Gadget Chains:** Hackers look for existing classes in the application (or its third-party libraries) that do dangerous things in their magic methods. They chain these "gadgets" together. If the server deserializes the hacker's payload, it triggers a domino effect of magic methods that ultimately results in code execution.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
