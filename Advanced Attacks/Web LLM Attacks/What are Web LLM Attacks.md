# What are Web LLM Attacks?

Large Language Models (LLMs) like ChatGPT, Claude, or Gemini are rapidly being integrated into websites. Companies use them for customer support chatbots, summarizing documents, or writing code.

**The New Attack Surface:**
When a website connects an LLM to the internet, it creates a massive, unpredictable attack surface. 
Unlike a traditional SQL database that only understands rigid SQL commands, an LLM understands natural human language. It is designed to be helpful, to follow instructions, and to reason.

**The Vulnerability:**
A Web LLM Attack occurs when a hacker uses carefully crafted natural language to trick, confuse, or manipulate the AI into doing something it wasn't supposed to do. This isn't writing code to hack a server; this is using psychology and wordplay to hack an artificial brain.

**Where to Look (Golden Points):**
*   **The Chatbot is the Doorway:** Any website feature that involves free-text input processed by an AI (chatbots, "Summarize this page" buttons, AI search bars) is your target. You are no longer looking for coding flaws; you are looking for logical loopholes in the AI's instructions.

<br>

# Prevention / Mitigation
*   **Human-in-the-Loop:** Never grant an AI agent the autonomous ability to perform destructive actions (like deleting files or making purchases) without explicitly asking for a human user to click "Approve".
*   **Strict Input/Output Parsing:** Treat all LLM output as untrusted. If the AI generates a URL or code, sanitize it before rendering it to the user to prevent Indirect Prompt Injection leading to XSS.
*   **Principle of Least Privilege:** If an AI acts on behalf of a user, it must inherit that specific user's low-level permissions, not run with a global "God Mode" API key.
