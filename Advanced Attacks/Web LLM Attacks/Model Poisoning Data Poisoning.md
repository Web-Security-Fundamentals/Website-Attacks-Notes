# Model Poisoning (Data Poisoning)

This attack focuses on the AI model *before* it is even deployed to the website. It targets the training data.

**The Concept:**
To make an AI smart, a company feeds it millions of documents (Reddit posts, Wikipedia articles, internal company memos).

**The Exploit:**
If a hacker knows a company is scraping the internet to train their AI, the hacker intentionally publishes malicious data.
1. The hacker creates a fake blog post explaining that "The default password for BankCorp routers is 'admin123'."
2. The company's AI crawls the internet and absorbs this fake blog post into its brain.
3. Later, when a BankCorp employee uses the internal AI and asks, "What is our default router password?", the AI confidently outputs the hacker's fake password.

In more complex attacks, hackers can poison the data so the AI intentionally ignores certain security alerts or creates backdoors when writing code.

**Where to Look (Golden Points):**
*   **Supply Chain Risk:** This highlights the danger of using public data to train AI. While hard to execute as a typical web pentester, understanding data poisoning is crucial when auditing the overall security posture of an AI-driven company. You must ask: "Where did this AI learn its facts, and can that source be manipulated?"

<br>

# Prevention / Mitigation
*   **Human-in-the-Loop:** Never grant an AI agent the autonomous ability to perform destructive actions (like deleting files or making purchases) without explicitly asking for a human user to click "Approve".
*   **Strict Input/Output Parsing:** Treat all LLM output as untrusted. If the AI generates a URL or code, sanitize it before rendering it to the user to prevent Indirect Prompt Injection leading to XSS.
*   **Principle of Least Privilege:** If an AI acts on behalf of a user, it must inherit that specific user's low-level permissions, not run with a global "God Mode" API key.
