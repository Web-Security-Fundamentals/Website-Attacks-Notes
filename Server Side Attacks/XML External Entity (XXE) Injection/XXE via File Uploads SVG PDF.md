# XXE via File Uploads SVG PDF

Developers often protect their APIs perfectly from XXE, but completely forget about file uploads.

**The SVG Flaw:**
An SVG (Scalable Vector Graphic) is an image format. But unlike a JPEG or PNG (which are binary pixels), an SVG is literally just an XML document. It uses XML tags to tell the browser how to draw lines and shapes.

Because an SVG is pure XML, it is processed by an XML parser.

**The Exploit:**
1. A website has a profile picture upload feature that accepts `.svg` files.
2. The hacker creates a malicious `avatar.svg` file.
3. Inside the SVG, the hacker writes standard XML, but includes an XXE payload:
   ```xml
   <?xml version="1.0" standalone="yes"?>
   <!DOCTYPE test [ <!ENTITY xxe SYSTEM "file:///etc/hostname" > ]>
   <svg width="128px" height="128px" xmlns="http://www.w3.org/2000/svg" version="1.1">
      <text font-size="16" x="0" y="16">&xxe;</text>
   </svg>
   ```
4. The hacker uploads the image.
5. When the server processes the image (often to resize it or check its dimensions using an image library like ImageMagick), the server's XML parser executes the `SYSTEM` command.
6. The server reads its own hostname file and literally draws the text of the hostname into the image. When the hacker views their profile picture, they see the server's secrets rendered as text in the image!

**Where to Look (Golden Points):**
*   **Image Processing:** Word documents (`.docx`), Excel spreadsheets (`.xlsx`), and SVG images are all just zip files containing XML. If a website accepts these files and attempts to read or process them on the backend, always upload a file weaponized with XXE payloads.

<br>

# Prevention / Mitigation
*   **Disable External Entities:** This is the silver bullet. Configure your XML parser to explicitly refuse to resolve external entities. (e.g., set `external-general-entities` to false).
*   **Disable DTDs Entirely:** If your application does not require custom XML definitions, disable the processing of Document Type Definitions (DTDs) completely to neutralize all variants of the attack.
*   **Use JSON:** Where possible, migrate modern APIs away from XML entirely and use JSON, as JSON parsers do not natively support dangerous features like entity resolution.
