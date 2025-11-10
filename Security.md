> What is your plan for making your system secure? 

Let's observe the OWASP 2021 and analyze which vulnerabilities are the most relevant and how we will handle them. 

### Injection

This vulnerability will be a huge aspect of our app, as the main purpose of the app lies on executing code written by the users. Although Judge0 already takes care of containerizing/sandboxing every piece of code that is submitted, which avoids in big parts users accessing to external resources, it is still possible to escape the code jail. For example, a [2024 issue](https://github.com/judge0/judge0/security/advisories/GHSA-h9g2-45c8-89cf) relates how a Symlink can be placed inside the sandbox directly, which can be leveraged to gain a full RCE over the sandbox. For this, we will sanitize the user input to the maximum, by banning the submissions that contain import statements. 
Concerning the regular user inputs (textboxes, image upload, etc.), we will make sure to sanitize every user input by replacing problematic characters for example, or only allow specific file extensions.

### Identification and Authentification Failure

Identification and Authentication Failure

Our application uses secure authentication mechanisms to verify user identities and protect credentials.

1. Primary Authentication Method: Google Sign-In
We primarily rely on Google OAuth 2.0 for user authentication. This offloads most security responsibilities such as identity verification, password protection, brute-force prevention, and session management to Google’s trusted infrastructure. User tokens and profile data are verified on our backend via Google’s secure API endpoints to prevent token forgery or misuse. We store only the minimal user data needed for authorization and profile management, and we do not store any passwords for Google-linked accounts.

2. Secondary Authentication Method: Email and Password
For users who create accounts directly with us, passwords are hashed using bcrypt before storage.
- Hashing occurs on the backend (trusted environment).
- Each password is salted and hashed with a computationally expensive algorithm, ensuring strong protection even if the database is compromised.
- Passwords are never stored or logged in plaintext.
- A password complexity policy (length and character diversity) will be added in the next iteration.
3. All authentication data will be transmitted securely via HTTPS, preventing credential interception during login. HTTPS will be implemented before the next production release.
4. Token Management
The backend issues JSON Web Tokens (JWTs) upon successful authentication.
Tokens are signed with a secret key and have defined expiration times. For development purposes, expiration is currently extended, but this will be shortened for production deployment. Token rotation and secure storage will be implemented in a later version.

### Broken Access Control

All access control logic will be implemented on the server side, ensuring client-side manipulation cannot bypass permissions. Administrative alerting mechanisms are planned to detect and log access control violations or privilege escalation attempts.

### Cryptographic Failures

The system will rely on HTTPS to encrypt all communication between client and server, protecting credentials, session tokens, and personal information from interception.
All secret keys and database credentials will be stored securely in environment variables rather than hardcoded in the codebase.

### Insecure Design

We employ unit tests and end-to-end (E2E) tests to detect potential security flaws at the design level.
Automated tests are integrated into our Continuous Integration (CI) pipeline, which runs on every branch push or pull request to prevent vulnerabilities from reaching production.

The rest of the vulnerabilities listed on OWASP tends to concern larger-scale app, with more users, more functionalities and more groups of privileges.

# Application

### Identification and Authentification Failure
Currently, we have implemented the following mechanisms: <br/>
1. [Google logging implemented](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py) provides a secure and reliable authentication process by leveraging Google’s robust infrastructure.
2. [Bcrypt password hashing](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py) is applied in the backend (trusted environment) to secure locally created accounts. A password policy will be enforced in the next iteration.
3. HTTPS is not yet implemented but will be added prior to the next release to secure all authentication traffic.
4.[JWT token management](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py) is already in place. Currently, tokens have extended expiration times for development, which will be reduced and complemented with safe token rotation for deployment.

### Insecure Design
Our project includes automated unit tests and end-to-end tests for both frontend and backend, triggered automatically in the CI pipeline.
These ensure continuous verification of system stability and early detection of vulnerabilities.
- [pipeline]( https://github.com/cristina-trofimov/thinkly/blob/main/.github/workflows/CI_Pipeline.yml)
- [backend testing folder](https://github.com/cristina-trofimov/thinkly/tree/main/backend/tests)
- [frontend testing folder](https://github.com/cristina-trofimov/thinkly/tree/main/frontend/tests)
