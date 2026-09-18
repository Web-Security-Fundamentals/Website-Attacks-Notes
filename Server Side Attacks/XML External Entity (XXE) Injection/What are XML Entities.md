# What are XML Entities

An XML Entity is essentially a variable. Just like you can define a variable in programming to save time, you can define an Entity in XML.

If you are writing a massive XML document and need to type your company name 1,000 times, you can define a custom entity at the very top of the document (in a section called the DTD, or Document Type Definition).

**The Syntax:**
```xml
<!DOCTYPE document [
  <!ENTITY company "BankCorp International">
]>
<data>
  <message>Welcome to &company;</message>
</data>
```

When the server's XML parser reads this document, it sees the `&company;` reference. It looks up the definition in the DTD, and automatically replaces it, outputting: "Welcome to BankCorp International".

**Where to Look (Golden Points):**
*   **The DTD:** Entities are perfectly safe when used like this. The vulnerability entirely revolves around the `<!DOCTYPE>` and `<!ENTITY>` tags at the top of the document. If you find an endpoint that accepts XML, your first test is always injecting a DOCTYPE to see if the parser rejects it or accepts it.

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
