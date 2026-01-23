# Deployment Plan
Our deployment plan involved delivering a stable version of the application for user testing and feedback. Both the frontend and the backend were deployed to a publicly accessible environment, allowing users to interact with the system through a real domain (i.e. [thinklyscs.com](https://thinklyscs.com/)).

We first verified the functionality of our website locally in a test environment, and once it was established that the core features of our website were functioning without error, we deployed to production.

Once it was deployed, we monitored the system to ensure there are no major issues. 

# User Feedback
## Overview
After deploying the website, we collected user feedback using a Google Form that participants completed after performing a set of predefined tasks on the platform. We asked users to complete four workflows: creating an account, creating a competition, creating an Algotime session, and creating a riddle (specifics regarding the workflows can be found in the [Worflows](#Workflows) section of this document). While they went through the workflows, we tried to provide as little guidance as possible to accurately test the usability of our website.

By minimally interfering during task execution, we were able to assess the intuitiveness of the interface, the clarity of navigation, and the effectiveness of system feedback following user actions, such as form submissions and publishing workflows. This helped us determine whether users received clear and immediate confirmation when actions were successful, as well as appropriate feedback when errors occurred.

## Workflows
### Creating an account
1. Navigate to [thinklyscs.com](http://thinklyscs.com/)
2. Create a new account 
3. Navigate to your profile
4. Attempt to change your password
5. Log out 
6. Create a new account by logging in to Google 

### Creating a competition
1. Go to [thinklyscs.com](http://thinklyscs.com/)
2. Login using the following credentials <br>
    a. Username: <email> <br>
    b. Password: <password>
3. Create a new competition.
4. Disable email notification
5. Publish competition
6. Edit an existing competition
7. View past leaderboards

### Creating an algotime session 
1. Navigate back to dashboard
2. Click Manage Algotime Sessions
3. Create a new algotime session 
4. Verify that the newly created session is displayed on the Manage algotime sessions page

### Creating a new Riddle
1. Navigate back to dashboard
2. Click Manage Riddles
3. Create a new riddle with a file
4. Verify that the newly created riddle is displayed on the Manage riddles page
