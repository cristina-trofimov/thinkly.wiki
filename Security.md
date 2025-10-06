> What is your plan for making your system secure? 

Let's observe the OWASP 2021 and analyze which vulnerabilities are the most relevant and how we will handle them. 

# Injection

This vulnerability will be a huge aspect of our app, as the main purpose of the app lies on executing code written by the users. Although Judge0 already takes care of containerizing/sandboxing every piece of code that is submitted, which avoids in big parts users accessing to external resources, it is still possible to escape the code jail. For example, a [2024 issue](https://github.com/judge0/judge0/security/advisories/GHSA-h9g2-45c8-89cf) relates how a Symlink can be placed inside the sandbox directly, which can be leveraged to gain a full RCE over the sandbox. For this, we will sanitize the user input to the maximum, by banning the submissions that contain import statements. 
Concerning the regular user inputs (textboxes, image upload, etc.), we will make sure to sanitize every user input by replacing problematic characters for example, or only allow specific file extensions.

# Identification and Authentification Failure

We plan on using a Google sign-in method, so all the identification and authentification will be handled there. 

# Broken Access Control

We will make sure that most, if not all, our access control is done on the server-side. Also, if time permits, we will implement admin alerts when access control failures happen. 

# Cryptographic Failures

The main thing that would protect the app from this vulnerability is using HTTPS instead of HTTP.

# Insecure Design

We plan on writing unit tests and performing automated and manual tests to test the overall security of the design.

The rest of the vulnerabilities listed on OWASP tends to concern larger-scale app, with more users, more functionalities and more groups of privileges.