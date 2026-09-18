# What is OS Command Injection?

OS (Operating System) Command Injection is one of the most critical vulnerabilities in cybersecurity. It occurs when a web application takes input from a user and passes it directly to the underlying server's operating system (like Linux or Windows) to be executed as a system command in a terminal.

**The Flaw:**
Imagine a website has a feature that lets you ping an IP address to see if a server is online. 
The developer writes a PHP script that takes the user's input (`127.0.0.1`) and drops it straight into a bash terminal command:
`system("ping -c 4 " + userInput);`

If the user behaves, the server runs: `ping -c 4 127.0.0.1`.

**The Exploit:**
Hackers know that in Linux (and Windows), you can chain multiple commands together using special characters like a semicolon (`;`). 
The hacker inputs: `127.0.0.1; whoami`

The server blindly stitches this together and runs it in the terminal:
`ping -c 4 127.0.0.1; whoami`

The server will ping the IP address, and then immediately execute the `whoami` command (which tells the hacker what user account the web server is running as). The hacker is now typing directly into the server's brain.

**Where to Look (Golden Points):**
*   **System Utilities:** Look for web features that obviously interact with the operating system. Network tools (Ping, Traceroute, DNS lookups), image converters (ImageMagick), video transcoders (FFmpeg), and file compression tools (zip/unzip) are notorious for passing user input directly to the command line.

<br>

# Prevention / Mitigation
*   **Avoid Calling OS Commands:** The best defense is to never use functions like `system()`, `exec()`, or `os.popen()`. Use built-in language libraries instead (e.g., use a native Python library to ping an IP rather than calling the terminal's `ping` command).
*   **Strict Input Validation:** If you must pass user input to a command, validate it against a rigid whitelist of acceptable characters (e.g., strictly alphanumeric).
*   **Use Safe Execution APIs:** If calling a command is unavoidable, use secure APIs that do not invoke a shell. Pass the command and its arguments as an array of strings (e.g., `subprocess.run(['ping', '-c', '4', user_ip])`) so hackers cannot inject shell metacharacters like `;` or `|`.
