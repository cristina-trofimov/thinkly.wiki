This page will describe the context of the Judge0 service, how to use it and how to connect to it.

# Context 

Judge0 is the service/API responsible for receiving submitted code, executing it, and validating it against predefined test cases to produce a PASS/FAIL result. It requires a specific configuration and sufficient technical resources to support the execution of multiple submissions concurrently. For this reason, the decision was made to deploy Judge0 on a dedicated machine.

### Evaluation of options

Several deployment options were evaluated and tested, including a physical server as well as cloud providers such as AWS, Azure, and GCP. While a cloud-based solution was initially appealing due to the availability of a static IP address and scaling, it was ultimately rejected due to cost. Maintaining the service online at all times for development and testing purposes would result in recurring expenses exceeding $30 per month. Consequently, a self-hosted solution was selected.

### Development 

Multiple machines, operating systems, and versions were tested during the development phase. These included Ubuntu 18.04, 20.04, and 22.04, as well as macOS Catalina and Sequoia. The need for extensive testing stemmed from Judge0’s reliance on containerization to securely execute submitted code. For each test, the operating system had to be installed, configured, and then deployed with Judge0 before being evaluated. For most of the tests, Judge0 was unable to run due to the use of tools that were no longer supported.

<img width="1550" height="987" alt="Machine being configured for the containerization" src="https://github.com/user-attachments/assets/00e4eb81-d04e-49e3-84ee-180ffbd95d88" />

Ultimately, Ubuntu 20.04 proved to be the most stable and reliable environment. This operating system was flashed onto one of the team member’s home servers and configured to host the Judge0 service.

Since the machine does not have a static public IP address, a workaround was required to allow constant and consistent access. A Discord bot was deployed on the Judge0 machine, configured to respond with the current public IP address when tagged in a designated Discord channel. This solution ensures that the service remains accessible to all team members at any time.

# How to use it

1. Tag the bot in the designated Discord channel. The bot will reply with the current public address:
<img width="361" height="123" alt="image" src="https://github.com/user-attachments/assets/7275c504-9a70-4a8c-88bf-870ad2f9efe4" />

2. Access the service's endpoints via the IP:
- http://IP_ADDRESS:2358/dummy-client
- http://IP_ADDRESS:2358/languages
- http://IP_ADDRESS:2358/submissions
- http://IP_ADDRESS:2358/docs
- ...