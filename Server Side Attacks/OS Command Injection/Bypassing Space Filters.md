# Bypassing Space Filters

Developers often try to implement basic security filters. If they know command injection requires spaces (e.g., `cat /etc/passwd`), they might write a rule that simply blocks any input containing a space character.

Hackers use shell features to bypass this restriction entirely.

**1. The Internal Field Separator (IFS):**
In Linux bash, `$IFS` is an environment variable that defaults to a space, tab, or newline. If you can't type a space, you just type `$IFS` instead.
Filtered: `cat /etc/passwd`
Bypass: `cat$IFS/etc/passwd`

**2. Brace Expansion:**
Linux shells allow you to use curly braces to generate arguments. 
Bypass: `{cat,/etc/passwd}` 
The shell automatically expands this to `cat /etc/passwd` before executing it.

**3. Redirection (`<`):**
Instead of using a space to tell a command what file to read, you can use the input redirection character.
Bypass: `cat</etc/passwd`

**Where to Look (Golden Points):**
*   **The Linux Shell is Complex:** Never give up just because a WAF or a filter blocks spaces or specific characters. The Linux bash shell is a programming language in itself, and there are dozens of obscure ways to encode, obfuscate, and bypass character restrictions.

<br>

# Prevention / Mitigation
*   **Avoid Calling OS Commands:** The best defense is to never use functions like `system()`, `exec()`, or `os.popen()`. Use built-in language libraries instead (e.g., use a native Python library to ping an IP rather than calling the terminal's `ping` command).
*   **Strict Input Validation:** If you must pass user input to a command, validate it against a rigid whitelist of acceptable characters (e.g., strictly alphanumeric).
*   **Use Safe Execution APIs:** If calling a command is unavoidable, use secure APIs that do not invoke a shell. Pass the command and its arguments as an array of strings (e.g., `subprocess.run(['ping', '-c', '4', user_ip])`) so hackers cannot inject shell metacharacters like `;` or `|`.
