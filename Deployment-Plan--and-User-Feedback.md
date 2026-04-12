# Deployment Plan
Our final deployment focused on delivering a stable version of the application for public use. The application still uses railway for backend and DB and Netlify for frontend. Since this release will allow the public (and stakeholders) to officially use the platform, we wanted to ensure all core functionality not only is fully implemented, but also works as expected without any issues. We also wanted to deploy a stable version to ensure that the transfer of the project to stakeholders is as easy and simple as possible. This included providing stakeholders with all relevant information regarding the project.

## Infrastructure

We utilized a split-hosting strategy to optimize for frontend performance and backend reliability:

- **Frontend (Netlify):** The frontend is hosted on Netlify. To support client-side routing (Single Page Application behavior) and prevent common 404 errors on refresh, we configured specific redirect rules to rewrite all requests to `index.html`.
- **Backend (Railway):** The backend API is deployed as a service on Railway.
- **Database (Railway):** We provisioned a PostgreSQL database as a separate, dedicated instance within Railway, distinct from the application service, ensuring modularity and data persistence.

## Continuous Deployment (CI/CD)

We implemented an automated deployment pipeline to ensure rapid iteration:

- **GitHub Integration:** Both Netlify and Railway are directly connected to our GitHub repository.
- **Automated Updates:** The pipeline is configured to trigger automatically. Every Pull Request merged or push made to the `main` branch initiates a fresh build and deployment on both platforms, ensuring the live site always reflects the latest stable code.

## Verification & Monitoring

1. **Local Testing:** Before deploying to production, we verified the functionality of the website locally in a test environment to ensure core features functioned without error.
2. **Production Monitoring:** Post-deployment, we continue to monitor the system to ensure stability and verify that the integration between the Netlify frontend and Railway backend remains seamless.

## The numbers:

How many total users:
- 1 Owners
- 2 Admins
- 14 new users (8 active) <br/>

**how:**  The numbers came from the database directly where we removed all of OUR (the teams) accounts and check when they were created at (new users are users that join during the second half of the third release).
  The active users where ones that made submissions.
  The owner is our stakeholder.<br/>

Most popular features:
- Coding page: <br/>
21 submissions and 12 solves with the most popular questions being No 51 (60 total page views). 9 solves were “easy” level and 3 were “medium”
- Manage Questions page: <br/>
28 questions were created by the admins and it is the most visited page by the admins and owner (24 views)
Competition page and algotime page each got 15 and 9 views
From the database, 88% of users are in dark mode<br/>

**how:** Dark mode, number of questions created, solves and submissions all came from the database. (User preferences, question, submissions tables were used for this). Page views were collected from posthog where we log user activity and api calls.

Here is an example of 1 user:
<img width="1919" height="994" alt="image" src="https://github.com/user-attachments/assets/09554983-5739-40b8-86ac-813d47725dde" />
Here we see our user: logged in, solved a question (number 78) and then navigated the website a bit

# User Feedback
## Overview
After deploying the website, we collected user feedback using a Google Form that participants completed after performing a set of predefined tasks on the platform. We asked users to complete four workflows: creating an account, creating a competition, creating an Algotime session, and creating a riddle (specifics regarding the workflows can be found in the [Worflows](#Workflows) section of this document). While they went through the workflows, we tried to provide as little guidance as possible to accurately test the usability of our website.

By minimally interfering during task execution, we were able to assess the intuitiveness of the interface, the clarity of navigation, and the effectiveness of system feedback following user actions, such as form submissions and publishing workflows. This helped us determine whether users received clear and immediate confirmation when actions were successful, as well as appropriate feedback when errors occurred.

For release 3, we organized a few in-person sessions of usability testing. Each of these was planned with a small group of 3-4 new users who had never seen the app and we first gave time for users to free roam the app before asking them to do a few tasks. We also held a small mock competition to test the load and to see how users would react in the moment. Since this is the last iteration, we fixed most issues right after they came up.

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
6. Edit an existing competition so it sends email to thinklycsc@gmail.com
7. View past leaderboards and telling us which position they got for competition X
8. Download the algotime leaderboard and add a competition leaderboard in the same excel

### Creating an algotime session 
1. Navigate back to dashboard
2. Click Manage Algotime Sessions
3. Create a new algotime session that spans over many weeks
4. Verify that the newly created session is displayed on the Manage algotime sessions page
5. change the riddle for the algotime and the name of one of the sessions

### Creating a new Riddle
1. Navigate back to dashboard
2. Click Manage Riddles
3. Create a new riddle with a specific picture
4. Verify that the newly created riddle is displayed on the Manage riddles page

### Creating a new Question
1. Navigate back to dashboard
2. Click Manage Questions
3. Create a few new questions
4. Put 2 questions on the homepage
5. Modify one of the question's test cases and title

### Coding on the app
1. Accessing the coding page for a question on the homepage
2. Change language
3. Solve the question and view the submission

### Participating in a competition
1. Finding 2 different ways of accessing a competiton
2. looking at a past competition from users point of view
3. completing 2 questions in the competiton (which includes the riddles that come with it)
4. find you score in the leaderboard

