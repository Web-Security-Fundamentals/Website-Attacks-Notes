# The Problem with Default and Weak Credentials

Despite all the advanced hacking techniques available, one of the most common ways massive networks are compromised is completely mundane: someone forgot to change a default password.

When companies buy expensive enterprise software, network routers, or database servers, they usually come out of the box with a default login, like `admin` / `admin`, or `root` / `password`. 

Because IT teams are busy, they often install the software, get it working, and tell themselves they will "change the password later." Later never comes. 

Similarly, developers often create hidden "backdoor" accounts or test accounts (like `testuser` / `test1234`) while building the application to make testing easier, and forget to delete them before the website goes live to the public.

**Why it's so dangerous:**
Hackers have massive databases of every default password for every piece of software ever made. They build automated bots that scour the entire internet 24/7, just looking for login screens and trying `admin / admin`. When they find one, they instantly have administrative access to the network without writing a single line of exploit code.

**Where to Look (Golden Points):**
*   **Admin Panels and Portals:** If you find a login screen for something like Tomcat, Jenkins, WordPress, or a router dashboard, always try a list of standard default credentials before trying complex exploits.
*   **Source Code:** Look through the frontend JavaScript files or public GitHub repositories for the company. Developers frequently accidentally hardcode test passwords or API keys directly into the code.

<br>

# Prevention / Mitigation
*   **Enforce Strong Passwords:** Require passwords that are long and complex, and check them against known lists of breached passwords (e.g., HaveIBeenPwned API).
*   **Implement Multi-Factor Authentication (MFA):** This is the strongest defense against credential stuffing and phishing.
*   **Secure Session Management:** Generate highly random session IDs, set the `HttpOnly` and `Secure` flags on cookies to prevent theft via XSS, and ensure proper invalidation upon logout.
