# The Dangers of SVG and XML Uploads

Even if a website perfectly blocks scripts like `.php` or `.exe` and strictly only allows images, hackers can still attack it using certain image formats, specifically SVG.

**SVG (Scalable Vector Graphics)**
Unlike a JPEG or PNG, which is made of pixels, an SVG is actually just a text file written in XML code that tells the browser how to draw shapes. 

Because it's just code rendered by the browser, **SVG files support JavaScript.**

A hacker can create a perfectly valid SVG image, but hide a malicious XSS payload inside it:
```xml
<svg xmlns="http://www.w3.org/2000/svg">
  <script>alert("XSS via Image!");</script>
</svg>
```
If the website allows SVG uploads and displays them directly to other users, the hacker has achieved Stored XSS.

**XML Files**
If a site allows XML document uploads (like for bulk importing data), it is vulnerable to an attack called XXE (XML External Entity). A hacker can inject malicious code into the XML that forces the server to read its own internal system files (like passwords) and return them, or launch SSRF attacks against the internal network.

**Where to Look (Golden Points):**
*   **Vector Art and Logos:** Features that ask you to upload a company logo or an icon often accept SVGs. Upload an SVG containing an XSS payload and see if it executes when you view your profile.
*   **Data Imports:** Features that say "Import Users via XML or CSV" are massive targets for XXE attacks.

<br>

# Prevention / Mitigation
*   **Never Trust the Extension or Content-Type:** Attackers can easily spoof these. Verify the file contents using a secure library to ensure an uploaded image is actually a valid image.
*   **Store Files Outside the Web Root:** Uploaded files should be saved in a directory that the web server cannot execute scripts from. Alternatively, store them securely in cloud storage (like an AWS S3 bucket).
*   **Rename the File:** Never save the file using the name provided by the user. Generate a random, unique alphanumeric string for the filename to prevent path traversal and script execution via obscure extensions.
