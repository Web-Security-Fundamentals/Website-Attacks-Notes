# Defending Against LLM Attacks

Securing LLMs is arguably the hardest challenge in modern cybersecurity because you are fighting against human language, not predictable code. There is no silver bullet.

**1. Assume the LLM is Compromised (Defense in Depth):**
You must design the system assuming the hacker *will* successfully jailbreak the AI.
If the AI has an API tool to delete users, the API itself must double-check the human user's permissions *before* executing the AI's request. The AI should not hold "God Mode" keys.

**2. Human-in-the-Loop:**
For any destructive action (sending an email, deleting a file, buying a stock), the AI should only *prepare* the action, and force a human to click a physical "Approve" button before it executes.

**3. Strict Input/Output Parsing:**
Don't just pass raw text to the AI. Use strict templates. 
More importantly, filter the *Output*. If the AI tries to output a URL (like in an Indirect Prompt Injection attack), the system should detect the URL, strip it out, or run it through a malware scanner before showing it to the user.

**Where to Look (Golden Points):**
*   **As a Tester:** LLM security is a game of probability. You might fail to jailbreak a model 9 times, but the 10th specific phrasing might crack it wide open. Successful testing requires creativity, psychological manipulation, and relentless persistence with varying prompts.

<br>

# Prevention / Mitigation
*   **Human-in-the-Loop:** Never grant an AI agent the autonomous ability to perform destructive actions (like deleting files or making purchases) without explicitly asking for a human user to click "Approve".
*   **Strict Input/Output Parsing:** Treat all LLM output as untrusted. If the AI generates a URL or code, sanitize it before rendering it to the user to prevent Indirect Prompt Injection leading to XSS.
*   **Principle of Least Privilege:** If an AI acts on behalf of a user, it must inherit that specific user's low-level permissions, not run with a global "God Mode" API key.
