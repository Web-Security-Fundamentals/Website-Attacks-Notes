# Denial of Service (DoS) via LLMs

Large Language Models are incredibly expensive and computationally heavy to run. Every word they generate requires massive GPU power.

**The Exploit (Resource Exhaustion):**
Hackers can exploit this to bankrupt a company or crash their servers.
1. **Infinite Loops:** A hacker provides a complex logical puzzle or asks the AI to write a massive novel, forcing the AI to generate text continuously for minutes, tying up server resources.
2. **Context Window Flooding:** Hackers paste a 100-page document into the chat and ask a complex reasoning question about it. This forces the server to process a massive "context window," burning CPU power.
3. **Tool Looping:** If the AI has a web search tool, a hacker can instruct it: "Search the web for the letter A, then search for B, then C, and summarize all results." The AI gets stuck in an infinite loop of making web requests, acting as an internal DoS bot.

**Where to Look (Golden Points):**
*   **Cost Analysis:** LLM attacks aren't always about stealing data; sometimes they are about inflicting financial damage. If an application doesn't have strict rate limits on how many prompts you can send, or how long the AI's response can be, a simple script can cost the company thousands of dollars in API fees overnight.

<br>

# Prevention / Mitigation
*   **Human-in-the-Loop:** Never grant an AI agent the autonomous ability to perform destructive actions (like deleting files or making purchases) without explicitly asking for a human user to click "Approve".
*   **Strict Input/Output Parsing:** Treat all LLM output as untrusted. If the AI generates a URL or code, sanitize it before rendering it to the user to prevent Indirect Prompt Injection leading to XSS.
*   **Principle of Least Privilege:** If an AI acts on behalf of a user, it must inherit that specific user's low-level permissions, not run with a global "God Mode" API key.
