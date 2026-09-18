# How Blind XXE Works

Often, an application accepts XML but doesn't print any of it back to the screen. It might just return a generic "Success" or "Failure" message. 

If you inject `&xxe;` into an email field, the server reads `/etc/passwd`, but since it doesn't show you the email field on the screen, you never see the file. This is Blind XXE.

**The Exploit (Error-Based):**
Sometimes, you can force the XML parser to crash and dump the file contents into an error message. 
Hackers do this by trying to load a file that doesn't exist, but using the *contents* of the file they want as part of the URL.

If the hacker wants `/etc/passwd`, they use advanced XML tricks (parameter entities) to read the file, and then force the server to try and open a URL that looks like this:
`http://non-existent-server.com/?data=[CONTENTS_OF_ETC_PASSWD]`

The server fails to find the URL and crashes, outputting an error to the user:
`XML Error: Could not resolve host http://non-existent-server.com/?data=root:x:0...`
The file contents are leaked directly inside the error message!

**Where to Look (Golden Points):**
*   **Verbose Errors:** If you suspect XXE but get no reflection, intentionally break the XML syntax (`<foo><bar></foo>`) or provide invalid entity paths. If the server spits back a detailed XML parsing error rather than a generic 500 error, you can likely exploit it using Error-Based Blind XXE.

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
