# Preventing OS Command Injection

Attempting to filter or sanitize user input before passing it to a shell is a losing battle. There are simply too many ways to bypass filters in bash.

**1. Avoid Shell Calls Completely (The Best Solution):**
The most secure way to prevent OS command injection is to never use the operating system shell in the first place. 
*   If you need to ping a server, don't use `system("ping")`. Use the programming language's built-in networking libraries (e.g., Python's `socket` library or PHP's `fsockopen`).
*   If you need to zip a file, use a dedicated ZIP library, not the OS command line.

**2. Use Safe APIs (Parameterization):**
If you absolutely must interact with a system binary, you must bypass the shell entirely. 
Functions like `execFile()` in Node.js or `subprocess.run()` in Python allow you to execute a binary directly, passing arguments as an array rather than a single string.
Example: `subprocess.run(["ping", "-c", "4", userInput])`

Because the command is never passed to a bash shell, shell metacharacters like `;` or `|` are treated as literal text (it will try to ping a server literally named `;`), rendering the injection impossible.

**Where to Look (Golden Points):**
*   **As a Tester:** Your job is to prove that developers took the easy route (concatenating strings) instead of the secure route (using safe APIs). Any input that results in an action interacting with the filesystem or network is a prime candidate for thorough fuzzing.

<br>

# Prevention / Mitigation
*   **Avoid Calling OS Commands:** The best defense is to never use functions like `system()`, `exec()`, or `os.popen()`. Use built-in language libraries instead (e.g., use a native Python library to ping an IP rather than calling the terminal's `ping` command).
*   **Strict Input Validation:** If you must pass user input to a command, validate it against a rigid whitelist of acceptable characters (e.g., strictly alphanumeric).
*   **Use Safe Execution APIs:** If calling a command is unavoidable, use secure APIs that do not invoke a shell. Pass the command and its arguments as an array of strings (e.g., `subprocess.run(['ping', '-c', '4', user_ip])`) so hackers cannot inject shell metacharacters like `;` or `|`.
