# Preventing XXE Injection

Preventing XXE is entirely about configuring the XML parser correctly. It is a configuration failure, not a coding failure.

**1. Disable External Entities (The Silver Bullet):**
The vast majority of applications do not need XML entities to function. The most robust defense is to simply configure the XML parser to categorically refuse to resolve any external entities.
In Java, for example, the developer must explicitly set a feature flag on the parser:
`factory.setFeature("http://xml.org/sax/features/external-general-entities", false);`
`factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);`

**2. Disable DTDs Entirely:**
If the application doesn't even need custom entities, the developer should go a step further and completely disable the processing of Document Type Definitions (DTDs). If the parser sees `<!DOCTYPE>`, it should instantly throw an error and drop the request.

**3. Use JSON:**
While not a direct fix for an existing XML system, the modern trend of replacing SOAP/XML APIs with REST/JSON APIs naturally eradicates XXE, as JSON parsers do not have features that execute external files or network requests.

**Where to Look (Golden Points):**
*   **As a Tester:** If a developer claims they fixed the XXE, always re-test using XInclude and Parameter Entities (`%name;`). Many developers apply a quick fix that blocks standard general entities (`&name;`) but forget to disable the more complex features of the XML parser.

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
