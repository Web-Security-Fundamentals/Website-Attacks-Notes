# Null Byte Injection (%00)

Null Byte Injection is an older, but historically devastating trick used to bypass security filters, particularly in applications written in C, C++, or older versions of PHP.

**The Flaw:**
In some programming languages, a "Null Byte" (represented as `%00` in a URL) is a special marker that tells the computer's memory: *"This is the end of the string. Stop reading here."*

However, high-level languages (like PHP) and low-level operating system functions (like opening a file) handle strings differently.

**The Attack:**
Suppose a developer wants to ensure users only download images. They write code that automatically adds `.jpg` to the end of whatever the user types:
`Fetch_File( User_Input + ".jpg" )`

If the hacker inputs `../../../etc/passwd`, the server tries to fetch `../../../etc/passwd.jpg`. The file doesn't exist, and the attack fails.

To bypass this, the hacker injects a Null Byte:
`../../../etc/passwd%00`

The PHP application adds the extension, creating the string:
`../../../etc/passwd%00.jpg`

When PHP hands this string to the underlying operating system to open the file, the OS reads `../../../etc/passwd`, hits the Null Byte `%00`, thinks the string is finished, and completely ignores the `.jpg` at the end. The hacker successfully grabs the password file.

**Where to Look (Golden Points):**
*   **Older Infrastructure:** This vulnerability was largely patched out of PHP in version 5.3.4. You will only find it on very old legacy systems, embedded devices, or poorly written C/C++ CGI scripts.
*   **Suffix Bypasses:** If you notice a site is forcefully appending an extension (like `.html` or `.pdf`) to your input, throwing a `%00` at the end of your payload is always worth a shot.

<br>

# Prevention / Mitigation
*   **Avoid Direct File Access:** Never pass raw user input (like a filename) directly to a filesystem API. Use indirect references, like mapping an ID (`?id=1`) to a file path stored safely in a database.
*   **Strict Whitelisting:** If you must use user input, validate it against a strict whitelist of allowed alphanumeric characters and explicitly reject slashes (`/`), backslashes (`\`), and dots (`.`).
*   **Jail the Environment:** Use chroot jails or modern containerization (Docker) to restrict the web server's access. Even if path traversal succeeds, the attacker is trapped in a folder and cannot access `/etc/passwd`.
