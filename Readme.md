## README Structure

### 1 What Is User Enumeration?

- an attack/technique where differences in application behavior (error messages, status codes, response length, timing) leak whether a given username exists, even when authentication otherwise fails.
- Why it matters: valid usernames narrow the attack surface for credential stuffing, password spraying, or brute force.
- Common vulnerable patterns: distinct error messages ("user not found" vs "wrong password"), different HTTP status codes/redirects, response length differences, timing differences.

### 2 Tools Used

- Burp Suite
- VPN client
- Browser configured to proxy through Burp
- OSINT username list provided

### 3 Methodology

Walk through attack is explained here _[username-enumeration-attack](Attack.md)_
