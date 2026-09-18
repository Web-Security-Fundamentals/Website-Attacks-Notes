# What is an External Entity XXE

The core of the vulnerability lies in the word *External*.

XML was designed to be incredibly powerful. When defining an entity, you don't just have to use a hardcoded string like "BankCorp". You can tell the XML parser to go fetch the data from an *external* source, like a URL or a file on the computer's hard drive.

**The Flaw (SYSTEM keyword):**
You do this using the `SYSTEM` keyword.

```xml
<!DOCTYPE foo [
  <!ENTITY secret SYSTEM "file:///etc/passwd">
]>
```

When you define an entity with `SYSTEM`, you are instructing the server's XML parser to literally pause what it's doing, go open the file located at `/etc/passwd`, read the entire contents of that file, and store it inside the `&secret;` variable.

**The Exploit:**
If the server's XML parser is outdated or misconfigured (which is extremely common), it blindly obeys the `SYSTEM` command. It reads its own highly sensitive password file and loads it into the XML document before processing the rest of the data.

**Where to Look (Golden Points):**
*   **The SYSTEM Check:** The moment you see an XML endpoint, inject an external entity pointing to an external server you control (e.g., `SYSTEM "http://your-server.com"`). If your server receives a ping, the target's XML parser is dangerously executing external entities.

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
