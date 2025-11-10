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
For users who choose to create an account directly with us (not using Google), we implement a secure local authentication flow:
Passwords are hashed using bcrypt, which applies a computationally expensive hashing algorithm with a unique salt for each password. This ensures that even if the database is compromised, the original passwords cannot be recovered. Passwords are never stored or logged in plaintext. Passwords must also meet a minimum complexity standard (length, character variety, etc.).

3. All authentication requests are transmitted securely over HTTPS.

4. Token Management
After successful login (whether through Google or local authentication), the backend issues a JSON Web Token (JWT) or similar session token. Tokens are signed using a secret key and have short expiration times to limit exposure. If refresh tokens are used, they are securely stored and rotated regularly.

### Broken Access Control

We will make sure that most, if not all, our access control is done on the server-side. Also, if time permits, we will implement admin alerts when access control failures happen. 

### Cryptographic Failures

The main thing that would protect the app from this vulnerability is using HTTPS instead of HTTP.

### Insecure Design

We plan on writing unit tests and performing automated and manual tests to test the overall security of the design.

The rest of the vulnerabilities listed on OWASP tends to concern larger-scale app, with more users, more functionalities and more groups of privileges.

# Application

### Identification and Authentification Failure
Currently we have: <br/>
1. [Google logging implemented](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py): Since this uses google's very strong architecture, we have a very secure way of logging in
2. Current we only have [Bcrypt](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py) implemented to hash the password. We are hashing in the backend because that is the trusted environement (compared to the frontend). The minimum password policy will come in next iteration.
3. Https is not yet implemented but will be before next release.
4. Currently we have [jwt](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py) implemented for tokens but we have a high token expirery time for developpement purposes which will be reduced when we deploy.We also need to implement a safe token rotation system.

### Insecure Design
We currently have Unit tests and end-to-end testing running on all branches for pushes and pulls. ([pipeline]( https://github.com/cristina-trofimov/thinkly/blob/main/.github/workflows/CI_Pipeline.yml), [backend testing folder](https://github.com/cristina-trofimov/thinkly/tree/main/backend/tests), [frontend testing folder](https://github.com/cristina-trofimov/thinkly/tree/main/frontend/tests))
