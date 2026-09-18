# PHP Deserialization (Object Injection)

PHP deserialization (often called PHP Object Injection) uses a human-readable text format, making it easier to understand and manipulate manually than Java.

**The Format:**
PHP uses letters to denote data types: `O` (Object), `s` (String), `i` (Integer), `b` (Boolean), `a` (Array).
Example: `O:4:"User":1:{s:4:"name";s:5:"Admin";}`

**The Vulnerability:**
The vulnerability occurs when developer uses the `unserialize()` function on user-controlled input (like a cookie or a `$_POST` parameter).

**The Exploit (PHPGGC):**
Like Java, hackers need to find "Gadget Chains"—existing classes in the application's code that have exploitable Magic Methods (`__wakeup`, `__destruct`, `__toString`).

Instead of building these chains by hand, hackers use a tool called **PHPGGC** (PHP Generic Gadget Chains). 
PHPGGC contains a library of known exploits for popular PHP frameworks (like Laravel, Symfony, or WordPress).

1. The hacker realizes the site runs Laravel.
2. They use PHPGGC to generate a serialized payload targeting a known Laravel gadget chain to execute `phpinfo()`.
3. They paste the payload into the vulnerable cookie.
4. The server runs `unserialize()`, the magic methods trigger, and `phpinfo()` executes.

**Where to Look (Golden Points):**
*   **The Signature:** Look for strings starting with `O:[number]:` or `a:[number]:`. These are often Base64 or URL encoded. 
*   **Code Review:** If you have the source code, grep for `unserialize($_GET`, `unserialize($_POST`, or `unserialize($_COOKIE`. If you find one, the application is highly vulnerable.

<br>

# Prevention / Mitigation
*   **Do Not Deserialize Untrusted Data:** This is the only bulletproof mitigation. If you must accept serialized data from a user, treat it as highly dangerous.
*   **Use Safe Formats:** Replace complex serialization formats (like Python's `pickle` or Java's native serialization) with simple, data-only formats like JSON.
*   **Digital Signatures:** If you absolutely must use native serialization, digitally sign the serialized data using HMAC to ensure it hasn't been tampered with by a user before you deserialize it.
