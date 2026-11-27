# Web Security Vulnerability Write-Ups (PortSwigger & Burp Suite)

**Overview:** Practical web application security lab write-ups completed in **PortSwigger Web Security Academy** using **Burp Suite Community Edition (`v2026.3.2`)** in Kali Linux. Each write-up documents the root cause, manual verification steps in Burp Proxy/Repeater, and server-side remediation.

---

## Lab 1: Unprotected Admin Functionality (Broken Access Control)

- **Category:** Access Control Vulnerabilities (OWASP A01: Broken Access Control)
- **Difficulty:** Apprentice
- **Tools Used:** Burp Suite Proxy (`HTTP history`), Burp Repeater

### Vulnerability Description
The application relies on "security through obscurity" by hiding the administrative endpoint instead of enforcing server-side authentication and role-based access control (RBAC). The hidden path is disclosed in `/robots.txt`, allowing any unauthenticated user to access administrative actions directly.

### Steps to Reproduce
1. Opened the lab in Burp's embedded browser and captured the initial `GET /` request in **Proxy → HTTP history**.
<img src="./lab1_http_history.png" alt="Lab 1 HTTP History">

2. Sent the request to **Repeater** and requested `GET /robots.txt`, which returned `200 OK` and revealed the restricted path `Disallow: /administrator-panel`.
<img src="./lab1_repeater_robots.png" alt="Lab 1 robots.txt Discovery">

3. Navigated to `GET /administrator-panel` in **Repeater** without administrative privileges; the server returned the full admin panel HTML containing user deletion endpoints (`/administrator-panel/delete?username=carlos`).
4. Sent `GET /administrator-panel/delete?username=carlos`, receiving `HTTP/2 302 Found` and completing the lab.
<img src="./lab1_repeater_deleting_carlos.png" alt="Lab 1 Unprotected Admin Action">
<img src="./lab1_solved.png" alt="Lab 1 Solved">

### Server-Side Remediation
1. **Enforce server-side authorization:** Verify user authentication and administrative role (`RBAC`) on every sensitive endpoint before executing any action.
2. **Deny by default:** Reject unauthenticated or unauthorized requests to `/administrator-panel/*` with `401 Unauthorized` or `403 Forbidden`.
3. **Avoid sensitive paths in `robots.txt`:** Never rely on `robots.txt` to protect administrative interfaces, and use `POST` requests with CSRF tokens for state-changing actions like user deletion.

---

## Lab 2: Information Disclosure in Error Messages

- **Category:** Information Disclosure (Verbose Error Handling)
- **Difficulty:** Apprentice
- **Tools Used:** Burp Suite Proxy (`HTTP history`), Burp Repeater

### Vulnerability Description
The application fails to handle unexpected input types gracefully and returns raw, verbose Java stack traces in `500 Internal Server Error` responses. This leaks internal application structure and the exact third-party framework version (`Apache Struts 2 2.3.31`), which attackers can match against known CVEs.

### Steps to Reproduce
1. Opened a product page in Burp's embedded browser (`GET /product?productId=1`, `200 OK`) and sent the request to **Repeater**.
<img src="./lab2_productid_request.png" alt="Lab 2 Normal Product Request">

2. Modified the integer parameter `productId` to a non-integer string (`GET /product?productId="example"`) and clicked **Send**.
3. The server responded with `HTTP/2 500 Internal Server Error` containing a full `java.lang.NumberFormatException` stack trace.
<img src="./lab2_non-integer_data_type_request.png" alt="Lab 2 Verbose 500 Error Response">

4. Scrolling to the bottom of the stack trace revealed the exact framework version: **`Apache Struts 2 2.3.31`**. Submitting this version solved the lab.
<img src="./lab2_solved.png" alt="Lab 2 Solved">

### Server-Side Remediation
1. **Disable verbose error messages in production:** Configure custom generic error pages (`400`/`500`) that never expose stack traces, library names, or software versions to end users.
2. **Validate input types:** Explicitly validate query parameters (`productId` must be a valid integer) and return a clean `400 Bad Request` on invalid input.
3. **Log errors internally & patch dependencies:** Write detailed stack traces strictly to protected server-side logs and keep third-party frameworks updated.

## Lab 3: SQL Injection Vulnerability Allowing Login Bypass

- **Category:** SQL Injection (OWASP A03: Injection)
- **Difficulty:** Apprentice
- **Tools Used:** Burp Suite Proxy (`Intercept` / `HTTP history`), Burp Repeater

### Vulnerability Description
The login endpoint constructs its database query by concatenating raw user input directly into a SQL statement without parameterization. As a result, SQL comment syntax in the `username` field causes the database engine to ignore the password verification clause, allowing authentication as `administrator` without knowing the password.

### Steps to Reproduce
1. Navigated to `/login` in Burp's embedded browser and submitted test credentials (`test` / `test`) to capture the `POST /login` request (including the one-time `csrf` token) in **Proxy → HTTP history**.
<img src="./lab3_http_history.png" alt="Lab 3 Captured Login Request">

2. Intercepted a fresh `POST /login` request and modified the `username` parameter in **Repeater** to comment out the trailing password check while keeping the valid `csrf` token and `password` parameter intact.
3. The server responded with `HTTP/2 302 Found` and `Location: /my-account?id=administrator`, issuing a new authenticated session cookie. Clicking **Follow redirection** completed the login and solved the lab.
<img src="./lab3_sql_injection.png" alt="Lab 3 Login Bypass 302 Redirect">
<img src="./lab3_solved.png" alt="Lab 3 Solved">

### Server-Side Remediation
1. **Use parameterized queries (Prepared Statements):** Never concatenate user input into SQL strings; bind `username` and `password` strictly as typed query parameters so input is treated as data, never executable SQL syntax.
2. **Enforce strict input validation & MFA:** Apply allowlist validation on usernames, store passwords using strong salted hashes (e.g., Argon2/bcrypt), and require Multi-Factor Authentication for privileged accounts.
