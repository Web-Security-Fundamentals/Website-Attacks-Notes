# Common Real-World SSRF Scenarios

SSRF vulnerabilities are almost always found in features designed to reach out to the wider internet. 

**1. File and Image Imports:**
Sites that let you upload an avatar by pasting an image URL. The server has to go download that image, making it a prime target.

**2. Webhooks & Integrations:**
Services like Slack, Discord, or project management tools that allow you to set up Webhooks (URLs that get pinged when an event happens).

**3. PDF Generators:**
Many modern apps create invoices or reports by taking HTML and turning it into a PDF. If you can inject an HTML image tag like `<img src="http://localhost/admin">`, the PDF generator will fetch that internal page and paste it into your PDF.

**4. Link Previews:**
When you paste a link into a chat app, it often generates a little preview card with an image and title. The server has to visit the link to get that data, opening the door for SSRF.

**Where to Look (Golden Points):**
*   **API Documentation:** Read the developer docs for the site you are testing. Look for API endpoints that accept `url`, `uri`, `webhook`, `target`, or `endpoint` parameters.
*   **Export Features:** Anything that exports data, generates a document, or fetches an external resource is worth testing.

<br>

# Prevention / Mitigation
*   **Strict Whitelists:** Only allow the server to fetch URLs from a strict, hardcoded whitelist of approved external domains.
*   **Network Segmentation:** Place the web server in an isolated network zone (DMZ) with firewall rules that explicitly block it from communicating with internal IP addresses (like `10.0.0.0/8` or `169.254.169.254`).
*   **Disable Unused URL Schemas:** Configure the HTTP client library to only allow `http://` and `https://`. Explicitly disable schemas like `file://`, `dict://`, or `gopher://` which attackers use to read files or pivot into internal services.
