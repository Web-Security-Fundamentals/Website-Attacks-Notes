# XInclude and Hidden XML

Sometimes, you can't inject a `<!DOCTYPE>` tag. 

This happens when a web application accepts standard user input (like a regular JSON form or a simple text field), takes your text, and then *internally* inserts it into an XML document on the backend before sending it to another service (like a SOAP backend).

Because you don't control the top of the XML document, you can't define traditional entities.

**The Exploit (XInclude):**
XInclude is a special feature in XML designed specifically to merge one XML document into another. It does not require a DTD or a `<!DOCTYPE>` tag. It can be placed anywhere in the document.

The hacker simply inputs an XInclude tag into a normal text field:
`username=Alice<xi:include parse="text" href="file:///etc/passwd"/>`

When the backend server wraps this in XML and parses it, the parser sees the XInclude tag. It pauses, opens `/etc/passwd`, and inserts the contents of the password file directly into the XML tree right where the hacker's name was supposed to be.

**Where to Look (Golden Points):**
*   **Blind Data:** If you suspect an application is taking your form input and talking to a legacy SOAP/XML backend, try injecting the XInclude payload into the text fields. Ensure you include the correct namespace (`xmlns:xi="http://www.w3.org/2001/XInclude"`) in your payload, as XInclude requires it to execute.

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
