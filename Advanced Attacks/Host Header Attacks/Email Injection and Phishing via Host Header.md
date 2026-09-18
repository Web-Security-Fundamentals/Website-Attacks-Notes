# Email Injection and Phishing via Host Header

We already discussed Password Reset Poisoning, but the danger of using the Host header extends to *any* email the system generates.

**The Flaw:**
Applications send emails for many reasons: order confirmations, newsletter signups, "invite a friend" features, or support ticket confirmations.
If the developers use the Host header to generate links or branding inside these emails, they are vulnerable to phishing campaigns that leverage the company's own infrastructure.

**The Exploit (The "Invite a Friend" feature):**
1. A hacker uses the "Invite a Friend" feature, but inputs a list of 10,000 victim email addresses.
2. The hacker intercepts the request and changes the Host header to `evil.com`.
3. The server generates 10,000 emails that look perfectly legitimate. They come from the bank's official email address (`noreply@bank.com`), so they completely bypass spam filters.
4. However, the body of the email says: "Your friend invited you to join! Click here: `https://evil.com/signup`".

The hacker has essentially used the bank's highly trusted email servers to send a massive, perfectly formatted phishing campaign.

**Where to Look (Golden Points):**
*   **Test all emails:** Don't just test password resets. Trigger every feature that sends an email (registration, receipts, notifications) while injecting your own domain into the Host or X-Forwarded-Host header. Check your inbox to see if your domain made it into the email body.

<br>

# Prevention / Mitigation
*   **Absolute URLs in Configuration:** Never rely on the HTTP `Host` header to generate internal links, password reset URLs, or script imports. Define the application's base URL explicitly in a secure configuration file.
*   **Whitelist Host Headers:** Configure the web server or load balancer to instantly reject any request (e.g., return a 400 error) if the `Host` header does not perfectly match the expected domain.
*   **Ignore X-Forwarded-Host:** Unless you have a specific, documented architectural need, disable the processing of `X-Forwarded-Host` and similar proxy headers at the application level.
