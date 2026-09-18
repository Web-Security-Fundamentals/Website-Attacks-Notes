# Blind Command Injection (Time Delays)

Many times, a developer passes your input to the command line, but the web application *does not* print the output of the terminal back to your web browser. This is called Blind OS Command Injection.

If you inject `127.0.0.1; cat /etc/passwd`, the server reads the password file, but you never see it. How do you know you actually hacked it?

**The Exploit (Time-Based):**
You use commands that force the server to freeze. The universal tool for this is the `ping` or `sleep` command.

Payload: `127.0.0.1; sleep 10` (or `127.0.0.1; ping -c 10 127.0.0.1`)

**How it works:**
1. You submit the payload.
2. The server executes the first part (maybe a network check).
3. The server executes the injected `sleep 10` command.
4. The web server freezes and waits for the terminal to finish sleeping before it sends the HTTP response back to your browser.
5. You look at your stopwatch. If the website takes exactly 10 seconds to load, you have 100% confirmation that your injected command executed.

**Where to Look (Golden Points):**
*   **The Silent Proof:** Time-based injection is the most reliable way to prove a vulnerability exists when you can't see the output. Always start your command injection testing with `sleep` payloads to quickly identify vulnerable fields.

<br>

# Prevention / Mitigation
*   **Avoid Calling OS Commands:** The best defense is to never use functions like `system()`, `exec()`, or `os.popen()`. Use built-in language libraries instead (e.g., use a native Python library to ping an IP rather than calling the terminal's `ping` command).
*   **Strict Input Validation:** If you must pass user input to a command, validate it against a rigid whitelist of acceptable characters (e.g., strictly alphanumeric).
*   **Use Safe Execution APIs:** If calling a command is unavoidable, use secure APIs that do not invoke a shell. Pass the command and its arguments as an array of strings (e.g., `subprocess.run(['ping', '-c', '4', user_ip])`) so hackers cannot inject shell metacharacters like `;` or `|`.
