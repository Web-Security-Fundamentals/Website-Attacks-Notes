# What is XML and how is it used

Before understanding XXE, you must understand XML (eXtensible Markup Language).

XML is a way for computers to share data. It looks very similar to HTML, using tags wrapped in angle brackets (`<name>Alice</name>`). However, while HTML tells a browser *how* to display data, XML only *stores* the data.

**How it's used in Web Apps:**
In the past, when a website's frontend wanted to send data (like a login request) to the backend server, it often wrapped that data in XML:

```xml
<login>
  <username>Alice</username>
  <password>Secret</password>
</login>
```

The backend server receives this, uses an "XML Parser" to read the tags, extracts the username and password, and processes the login. While JSON has largely replaced XML for modern APIs, XML is still heavily used in enterprise software, SOAP APIs, and complex document formats (like Word docs and SVG images).

**Where to Look (Golden Points):**
*   **The Content-Type:** Look for HTTP requests where the `Content-Type` header is `application/xml` or `text/xml`. Even if a website normally accepts JSON, try changing the Content-Type to XML and converting the JSON body into XML. Many backend frameworks will silently accept both, exposing a hidden XML parser!

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
