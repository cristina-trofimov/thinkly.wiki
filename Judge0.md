This page will describe how to use and connect to the Jude0 service.

# Context 

Judge0 is the service/API that will take the submitted code, run it, and check against the test cases to provide a PASS/FAIL result. It requires a special configuration and good technical specifications to be able to run multiple codes at the same time. This is why the decision of having a separate machine to run Judge0 was made. 

### Evaluation of options

Multiple options were considered and tested: a physical server, AWS, Azure, GCP, etc. 
Choosing a cloud option was the easiest choice because the resulting IP address would be static, but it would not free. Just to have the service running at all times to allow for developing and testing, the cost would accumulate to more than 30$ per month. 
Therefore, it is the self-hosting option that was chosen. 

### Development 

Numerous machines, OS, and versions were tested. These included Ubuntu 18.03, 20.04, 22.04, MacOS Sequoia and Catalina, and others. The special configuration is due to the containerization that Judge0 is using to run the submitted codes. During each test, the OS had to be installed, configured, installed with Judge0, and ran. I

<img width="1550" height="987" alt="Machine being configured for the containerization" src="https://github.com/user-attachments/assets/00e4eb81-d04e-49e3-84ee-180ffbd95d88" />

In the end, the OS that was the most reliable was an Ubuntu machine equipped with the 20.04 version. This image was flashed on one of the team members' home server. 

The IP of the machine was not static (thanks to the IP), so a little work-around was needed to get the IP address to access the machine. A Discord bot was put in place on the Judge0 machine, and it would reply with the public IP when tagged on Discord. This way, the service would be available at all times and by everyone

# How to use it

1. Tag the bot in the designated Discord channel. The bot will reply with the current public address:
<img width="361" height="123" alt="image" src="https://github.com/user-attachments/assets/7275c504-9a70-4a8c-88bf-870ad2f9efe4" />

2. Access the service's endpoints via the IP:
- http://IP_ADDRESS:2358/dummy-client
- http://IP_ADDRESS:2358/languages
- http://IP_ADDRESS:2358/submissions
- http://IP_ADDRESS:2358/docs
- ...