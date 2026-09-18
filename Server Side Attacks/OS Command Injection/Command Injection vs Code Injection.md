# Command Injection vs. Code Injection

These two vulnerabilities sound similar, and both result in a completely compromised server, but they attack entirely different parts of the architecture.

**OS Command Injection:**
You are injecting commands directly into the server's *operating system terminal* (Bash, CMD, PowerShell). 
*   The developer used a dangerous function like `system()`, `exec()`, or `shell_exec()`.
*   You use terminal commands like `ls`, `cat`, `ping`, or `whoami`.
*   Payload: `127.0.0.1; whoami`

**Code Injection (e.g., PHP Code Injection / Eval Injection):**
You are injecting code into the *programming language framework itself* (PHP, Python, NodeJS), not the operating system terminal.
*   The developer used a dangerous function like `eval()` which executes text as programming code.
*   You must use the syntax of that specific programming language.
*   Payload: `127.0.0.1"); phpinfo(); //`

**Where to Look (Golden Points):**
*   **The Error Tells All:** If you inject a semicolon (`;`) and the server returns a PHP error saying `Parse error: syntax error`, you are dealing with Code Injection (eval). If the server returns a terminal error like `bash: syntax error near unexpected token`, you are dealing with OS Command Injection.

<br>

# Prevention / Mitigation
*   **Avoid Calling OS Commands:** The best defense is to never use functions like `system()`, `exec()`, or `os.popen()`. Use built-in language libraries instead (e.g., use a native Python library to ping an IP rather than calling the terminal's `ping` command).
*   **Strict Input Validation:** If you must pass user input to a command, validate it against a rigid whitelist of acceptable characters (e.g., strictly alphanumeric).
*   **Use Safe Execution APIs:** If calling a command is unavoidable, use secure APIs that do not invoke a shell. Pass the command and its arguments as an array of strings (e.g., `subprocess.run(['ping', '-c', '4', user_ip])`) so hackers cannot inject shell metacharacters like `;` or `|`.
