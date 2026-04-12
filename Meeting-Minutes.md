> **Title is the date** <br>
**Atendance:** <people’s names> <br>
**Absent:** <people’s names> <br>
**Note taker:** <rotate person> <br>
**Notes:** <bullet points> <br>
**Action items:** <bullet points on what you will do, ideally linked to issues>


# Friday, September 19th, 2025

**Atendance**  
Ovyia,Nao, Cristina, Mid, Jackson, Lawrence, Boudour, Brandon, Constance, Julia, Renaud (stakeholder), Paulina (stakeholder)

**Absent**  
No one 

**Note taker(s)**  
Constance & Brandon 

**Notes**  
- Want an alternative website that can be personalized instead of using Leetcode
    - Want to keep features from Leetcode like runtime tracking
    - Must be secured
    - Must be sustainable for future SCS events
    - AlgoTime and Competitions on 1 website
- AlgoTime is a time to reunite with students once per week to practice Leetcode
    - Meant to practice for Interviews and Competitions
    - Right now, hosted in person and questions shared on Discord
- Want to use this for competitions as well
    - Competitions are Leetcode style questions
    - Announcements pop-up 
- Core features
    - “Lock” questions behind a riddle
        - Support multiple types of files -> image, audio, file download
        - Examples : where is Waldo, what’s this song, etc. (Always text input)
    - Spam-safety (custom cooldown before answering the same question many times)
    - Option to make text input case insensitive
    - Object-Oriented questions
        - Ex: write a function that returns a deep-copy of a graph
        - Our judging system must be able to accept custom class as a return value, and evaluate it based on the actual data (not just stdout)
    - Admins should be able to upload questions using JSON
        - Stakeholders are not tied to JSON, but it should be serializable and easy to use.
- “Nice to have” features
    - Embedded links (like Notion or Twitter)
    - Community features like Leaderboards (might become core in the future)
    - Announcements pop-up in real-time

**Action items**  
- Riddles will be sent after the first competition (to avoid any leaks), so after October 11th
- They agreed to have a different name to AlgoTime. We’ll send ideas so that Alex can see it
> Update : The name was determined to be **Thinkly**
- Research on the choice of the judging tool, it needs to actually check the graph 

# Wednesday, September 24th, 2025
**Attendance**
Midhurshaan, Julia, Nao, Jackson, Boudour, Constance, Julia, Jackson, Cristina, Lawrence , Renaud(Stakeholder), 

**Absent**
Brandon

**Note Taker(s)**
Constance, Oviya

**Notes**
- Went over general features and discussed those that were relevant
- Verified List done by Tina
- Separateed action items for next week 

**Action Items**
- Figma Mockups - Boudour, Julia, Midhurshaan 
- Setting up Pipelines - Nao 
- Architecture - Constance
- User Stories - Cristina, Jackson
- Personas - Oviya 



# Wednesday, October 1st, 2025

**Attendance**
Midhurshaan, Julia, Nao, Jackson, Boudour, Constance, Julia, Jackson, Renaud(Stakeholder), Alex(Stakeholder)

**Absent**
Brandon, Cristina, Lawrence 

**Note Taker(s)**
Oviya, Lawrence

**Notes**
Constance worked on Architecture 

- Overview of Figma Mockups till now and our questions 
    - Do we want 2 separate accounts? 
      No, one account for AlgoTime and Competitions.
    - Do we want a calendar feature? 
      Yes, Could be interesting having it on the top banner 

- Possible Features 
    - We should display a leaderboards while coding
    - We should not use memory usage while calculating the scores
    - Use number of attempts and time to determine the scores
    - Stakeholder said to refer to Kattis website to get an idea of scoreboard and other possible features 
    - On main page we should have a live view of the leaderboard - under the header and description 
    - Have a setting to freeze/hide the leaderboard during the last 30 minutes, or when chosen. Essentially, delay the reveal of winners. 
    - Two types of competition time setting.(Between both types prioritize fixed time competitions)
    1. Attempt the task within a timeframe given a specific amount of time. <br>
    _Ex: Competition available from 9-5, you have 2 hours to complete as many challenges as possible_
    2. Competition is available for a fixed amount of time, and the best score wins. 
    - Currently:  Everyone is in one room and they all start at the same time


- Infrastructure
    - They do not already have servers
    - Max number of people in a competition is 100
    - Monthly Budget is 50$
    - Prefer cloud based
    - Prefer to not school for server

**Action Items**
- Meeting 4th of October, to go over features and determine story points with the team ->Finish user stories by then
- Meeting with stakeholder next Tuesday, Oct 8th at 8pm to finalize features 
- Send Alex list of features on the 6th 

# Saturday, October 4th, 2025
**Atendance:** Cristina, Jackson, Julia, Lawrence, Mid, Nao, Oviya, Brandon <br>
**Absent:** Boudour, Constance <br>
**Note taker:** Nao, Oviya <br>
**Notes:**  <br>
Today we are doing planning poker <br> <br>

***Issues done: (FORMAT: issues number - notes)*** <br> <br>

- Parent: #5 - Admin operation  <br>
    - #32 - Quick issue and doesnt have too much impact <br>
    - #33 - <br>
    - #34 - <br>
    - #35 - The riddles will be considered as any other questions for us <br>
    - #36 - <br><br>


- Parent: #7 - Scoreboard<br>
    - #17 - scoreboard will auto update every minute regardless of what. We will not use a  cache database so we are limited in how often and how quick to update<br>
    - #18 - Static leader board.<br>
    - #8 -  we are unsure this issue needs to exist, we will ask stakeholder next time<br><br>


- Parent #12- Authentification & Accounts<br>
    - #19 - Email sign up: user can choose any email they want (conU mail, gmail, ect.)<br>
    - #20 - Login & logout sessions: <br>
    - #21 - Admin vs user login: 1 login and it redirects to correct type (user, admin)<br><br>

- Parent #14- Competition Vue<br>
    - #22: Competition vue admin<br>
    - #23:Competition vue user<br>

- Parent #15 - riddle locks<br>
    - #24: high prio because audio is heavy, issues is a nice to have<br>
    - #25: same as question management<br><br>

- Parent #16 - Community Tools<br>
    - #26: post forms, add to issue: report to admin button if they wish to report the post<br>
    - #27: unsure of exact format (visually)<br><br>

- Stand alone issues<br>
    - #13: all documentation for databases ( we will add an issue for implementing the db)<br>

***other notes***

- For DB issues
    - 1 issue for schema
    - 1 issue for actual implementation
- add screenshots of figma to all  ui issues

- What patterns to use: observer (notifs), consumer producer ( when one thing update then everything elser that follows will)

- Cristina will start more of a timeline for all issues: exp: issues in progress for the ones for this iteration, visual planning for next sprints (roadmap)

***Questions for Stakeholders:*** <br>
1- do they only want notification in the app or also via email/phone message<br>
2- ask about issues 8: export leaderboard<br>
3- do we want history of leaderboard? <br>
4- Deployment plan<br>
5- what exactly are the notifications  <- asked on discord<br>

> answers:<br> 1- emails <br> 2- export as a table when looking at the leaderboard to be able to cleanly paste else export as excel <br> 3- see past competitions buttons in show past competition: NICE TO HAVE, all competition history with all placements (by default show 5 and then expand to see everyone) also nice to show the questions <br> 4- test it internally within algo time <br> 5- sign up for competition notification (day before and 5 min before) by default - everyone with an account - on sign up: get notification yes/no (NICE TO HAVE). toggle is for send email or not about competition. BASIC TEMPLATE IS SEND AND THEN PUT HYPERLINK OR SMT IN EMAIL SO THEY GET MORE INFO OR PUT EVERYTHING IN EMAIL. ADMIN DOESNT NEED TO WRITE THE EMAIL. (see meeting notes for 8 september)

***Questions: for release notes***
Estimate how much you would charge the stakeholder for this iteration:  what do they mean
-> ask the teacher: does he mean how much we paid in $$ or about our labour?
For now we will leave as how much we paid ( 0$ in iteration 1 but we will link the budget)

**Action items:**

***TO-DO***  <br>
- Flow Diagram, Sequence diagrams, Domain Model  <br>
- Db Schemas  <br>
- Look into design patterns  <br>
- Finish up the mockups and paste them in their corresponding issues <br>
- Fill up the wikis  <br>
    - Architecture and class diagram  <br>
    - Deployment  <br>
    - Missing knowledge (whenever research is done) not a to-do <br>
    - Name conventions <br>
    - Security (Constance) <br>
- Look into launch darkly  <br> <br>

***split***
- Mids: finish mockups 
- Jackson: finish issues, Diagrams
- Julia: Diagrams
- Brandon: DB schemas, commit naming research
- Nao: DB notifications, look into Postgres and setting up Railway.app
- Boudour: Deployment and name conventions wiki (steal a popular naming convention, 1 for react and 1 for python)
- Lawrence: SonarQube
- Oviya: diagrams
- Constance: judge0, security wiki
- Cristina: planning for next few sprints (Backlog)

# Saturday, October 8th, 2025

**Atendance:** Cristina, Jackson, Julia, Mid, Nao, Oviya, Brandon, Constance, Boudour, Lawrence, Renaud(Stakeholder), Alex(Stakeholder)<br>
**Absent:** None <br>
**Note taker:** Julia, Oviya <br>
**Notes:** 

General Questions:<br>
- Did we want a history for the leaderboard?: competition page shows upcoming or current, and the bottom could have “show past competition button”/”show more”. <br>

> > Ideally, all competition history. Past contest: default leaderboard top 5, but can see all, also show questions<br>

- Make the leaderboard copyable into an Excel sheet (cells are copied) or make export csv if easier. Copy paste more user-friendly

- Email: “Competition starts in 1 day, are you interested?”, send an email 5 min before a competition to everyone with an account and after the competition
- Toggle: sends notification -> to decide if they want to send a notif or not
- While making the competition: name, date, time, location -> go into email template
- Automate template - redirect to page. When you get an email it redirects you to the page
- Show upcoming competitions (dates,) and past comps buttons on the same page
- At the bottom there's a button to see past competition which opens a new page 
- Hacker rank competition: they use DSL to format a question for many languages -> NOT RECOMMENDED FINALLY -> don't support day datatypes

Overview of all the issues: <br>

Chats: <br>
- No need to have chats, threads are okay to have 

Riddles: <br>
- Some questions not part of comp could also have a riddle lock (have the option to add one)
- Competitions may or may not have a riddle
- Competitions could have 1 or more questions. Add toggle for “must be completed before moving on”
- Changed attempts limited on issue #15 Riddle locks 

Competition Setup:<br>
- If there are 1 or more competitions, click on them, then show when it starts, otherwise say available now.
- Click join, and see the competition dashboard
- Can we rename to question view and then competition view - issue #14
- When you click the competition, it says upcoming then it gives a description.
- If it is competition time, when you open, you click join. At the top you'll see a leaderboard, a list of questions, a description of the - competition (room details, welcome message, general info)
- There is a fixed start time
- Once competition finished no one can edit
- Cooldown period for riddles

Roles:<br>
- 3 roles: generic user roles, admin, owner
- Admin vs owner: owner can assign and unassign admins
- Only one owner

Pages:<br>
- My account page: Number of competitions you completed, how many competitions you won, if possible also link to the questions that you completed
- Calendar View Page 
- Home page: It has questions tab-home page (all questions), algotime tab, competitions tab, stats tab/profile (4 tabs total)

Scoreboard:<br>
- You track time, score of competitions, number of questions completed, number of questions completed and when it was completed

Admin Pages: <br>
- Admins should be able to go in user and do crud, can update competition and do crud 

What does the admin submit when making a competition? <br>
- Define function signature, this function takes in these parameters, bla bla, then upload test cases, the rest should work for different languages 


Interesting to look at from stakeholders :
Algolounge GitHub -> public -> questions -> will see how they handle questions



# Monday, October 13, 2025
**Attendance**
Midhurshaan, Tina, Boudour, Brandon, Jackson, Lawrence, Nao, Oviya

**Absent** 
Constance, Julia

**Note Taker(s)**
Midhurshaan, Jackson

**Notes:** <br>
Finished DB schemas<br>
Need to add them to Wiki<br>
Need to modify class diagrams<br>
Make stakeholder requested changes<br>
Make sequence diagrams<br>
Finished mockups on figma<br>
Update the images attached to issues on github<br>
Make sub-tasks for DB or increase story points<br>
Max number of people = 100 (in a competition)<br>
We could have more accounts than tht<br>
Email sending<br>
One the day before<br>
One the day after
Add a component for adding questions in dashboard, they want a bank of questions where they can assign questions to specific competitions<br>
Make iterations end on sundays to not get overdue for iterations
<br><br>

Questions:
Do we want to have google login
We will assume tht we do

**Action items:**  <br>
TODO:
- Jackson -> issue #34
- Boudour and Julia -> issue #33
- mid -> issue #36 (Hard-code stuff for now)
  - also update the screenshots in the issues
- brandon, nao -> DB
- constance -> judge0
-Law->Frontend
- Ovi -> UI for home page
- Tina -> google sign in

***
# Monday, October 27, 2025
**Attendance**
Midhurshaan, Cristina, Boudour, Jackson, Lawrence, Nao, Oviya, Julia, Constance

**Absent** 
Brandon

**Note Taker(s)**
Oviya

**Notes:** <br>
Assigned everyone their tasks:
- assigning new task to Julia making a new mockup for email page 
- Julia creates FE for competitions
- Nao works on databse
- Jackson works on BE for competitions 
- Oviya works on Home Page BE
- Mid works on BE for crud operations for admin
- Constance works on Judge0
- Law works on coding page and sonarqube
- Boudour does manage competition UI and admin dashboard BE
- Jackson, Oviya, Julia finish diagrams
- Anyone who is free will take up any wiki pages left 


For next meeting: 
- Need to go over requirements for release 

***
# Monday, October 29, 2025
**Attendance**
Midhurshaan, Cristina, Boudour, Brandon, Jackson, Lawrence, Nao, Oviya, Julia

**Absent** 
Constance

**Note Taker(s)**
Jackson

**Notes:** <br>

UI/UX
* 	Breadcrumbs: Remove global “Home › …” breadcrumbs. Use breadcrumbs only where there’s real hierarchy (e.g., Algo Time › Question X, Dashboard › Manage Accounts).
* 	Hover states: Non-buttons should not look interactive. (e.g Homepage banner button)
* 	Fix rounded corners mismatches in comeptition page in the solution area

Roles & Permission:
* 	Admin dashboard visibility: Only visible to Admin/Owner.
* 	Account deletion: Keep accounts by default (for longitudinal stats). Include deletion as a rare admin tool.
* 	Role model: Owner (1) > Admin > User. Only Owner can grant/revoke Admin.

Analytics to track:
*        New accounts over last 24h (sparkline + number).
*        Participation over time (overall & by competition).
*        Questions solved count (hour, 24h, 7d).
*        Avg time-to-solve by difficulty (trend).
*        Number of logins (daily).

Competition flow (backend/logic)
* 	States: SCHEDULED → LIVE → ENDED.
* 	Join rules:
* 	SCHEDULED: Users can Join (pre-join).
* 	LIVE: Users can Join now (enter late).
* 	ENDED: Join disabled.
* 	Roster: Users appear in roster on join (not only on first submit). Handle “joined but never submitted” as valid participant with 0 submissions.
* 	Concurrency target: handle 100 concurrent users (baseline requirement surfaced).

Open questions (needs quick decisions)
* 	Scoring for late joiners: any penalty or just timeboxed attempts within remaining window?
* 	Official tests visibility: show only sample tests; hide full suite until after competition?
* 	Language set at launch: Python/Java/C++ confirmed—do we also include JS?
* 	Account deletion policy: hard delete vs. soft delete (recommend soft delete to preserve metrics).



***
# Thursday, November 6th 2025
**Attendance**
Midhurshaan, Cristina, Boudour, Brandon, Jackson, Lawrence, Nao, Oviya, Julia

**Absent** 
Constance

**Note Taker(s)**
Cristina, Lawrence

**Notes:** <br>

Reviewing what everyone has done and the progress to date based on the project dashboard

**Release prep:**  <br>
* Checking in that everyone is confident on their contribution for the release
* Push Lawrence’s PR so that we can present
* Have planning for next iteration
* Adding frameworks justification
* Set up presentation

**Action items:**  <br>
TODO:
- Fix Sonnarqube small issues, rework question creation schema (Brandon)
- Follow the same api standard (use axios)
- Add any and every independent learning (everyone)
- Add missing issues, Linter (eslint) (Cristina)
- Create competition UI (Julia)
- Finish homepage backend (Oviya)
- Create competition backend (Jackson)
- Manage user back and frontend connections (Mid)
- Wiki: add frameworks and libraries justification
- Evolution of design and implementation (in issues for everyone)
- Wiki: Societal risk -  improve or add?
- IN ALL RELEASES: (If you were consultants or employees, how much would the project cost?)
- Wiki: pipeline steps (Nao & Law)
- Continuing on code editor and terminal (Lawrence)
- Rework the read me
- Wiki: which parts of the projects are covered by tests & mention mock frame (Cristina)
- Wiki: which logging utility you used for frontend and backend and config file
- Check Central logger utility (Cristina)
- Load testing or profilers tools (Pick some areas for which you want to improve performance. Write a short explanation with evidence in wiki. Provide links to the code. Some examples: caching, pagination, lazy loading, efficient data structures and algorithms, etc. , If the app has no performance requirements, mention why. If the app has no performance requirements, mention why. ) (Nao)
- Wiki: document security considerations and how you addressed them and provide links to code. If the app has different or no security needs, mention it in the wiki and explain why. You can implement different security
- Wiki: what flows you have implemented that don’t just call third-party APIs and provide links to them in the code.
- Wiki: list which framework best practices you followed, with links to implementation in code. 
- Wiki, mention architecture and how it matches your directory structure.
- Work on presentation (everyone)
- Peer evaluation (due: 17 nov)


***
# Monday, November 10th, 2025
**Atendance:** 
Brandon, Cristina, Jackson, Lawrence, Midhurshaan, Nao, Oviya

**Absent:** 
Constance, Boudour, Julia

**Note taker:**
Lawrence, Brandon

**Notes:** 
Short meeting to review everybody's progress.

**Action items:** 
- Brandon is still working on Load Testing wiki, gonna be done before the release deadline
- Mid also needs to finish a few wikis
- Need to reformat the release
- Jackson needs to do the cost of this iteration
- Need to finish the presentation slides
- Remind everyone that there are still 5 unclaimed slides to work on.


***
# Wednesday, November 12th, 2025
**Atendance:** 
Brandon, Cristina, Jackson, Lawrence, Midhurshaan, Nao, Oviya, Julia, Renaud(Stakeholder)

**Absent:** 
Constance, Boudour

**Note taker:**
Mid, Brandon

**Notes:** 
- Fix breadcrumbs for the home page.
- Update the Past Leaderboards page with pagination or scrolling (scrolling preferred by Alex).
- Implement a "Copy from table" feature (or Download CSV) for old leaderboards; verify that pasting into Excel maintains cell separation.
- Transition to messaging for small updates in the future rather than holding full meetings.
- Ensure riddles are only linked to questions within a competition instance.
- Maintain the current UI implementation of two separate cooldown timers for riddles and questions.
- Plan for preset email notifications using an official SCS/Thinkly domain and templates once the domain is purchased.
- Update Admin Stats to include time period filters and the ability to filter by AlgoTime or competitions individually.
- Adjust the "Create Competition" button height to match other cells in the manage competitions view.

**Action items:** 
- Julia – fix breadcrumb bug / research for docker central logger
- Mid – finish manage accounts page backend connection and remove the create user button
- Oviya - Algotime competition 
- Nao -Leaderboards, current, bug 
- Law - Code editor 
- Jackson - Riddle documentation, 
- Brandon - DB tasks, bug for user ID
- Boudour – continue working on admin dashboard backend
- Tina – Role based access / refactoring


***
# Wednesday, November 19th, 2025
**Atendance:** 
Brandon, Boudour, Jackson, Lawrence, Nao, Oviya, Constance, Midhurshaan

**Absent:** 
Cristina, Julia

**Note taker:**
Nao, Brandon

**Notes:** 
- A new .env folder has been added to the backend.
- Database architecture update: AlgoTimeQuestions and CompetitionQuestion have been merged into a single Question entity.
- Discussion on AlgoTime sessions: Determined they require start/end times and a repeat function (with a mandatory end-repeat date). Repeated sessions will be linked via an algotime_series_name ID.
- Riddles update: Audio files will not be included in this iteration; potential future hosting on Supabase depending on reusability.
- UI considerations: Adding a filter for selecting questions and potentially replacing the banner with a countdown.

**Action items:** 
- Constance: Push local judging system changes to GitHub and set up temporary hosting on a personal machine.
- Lawrence: Fix Codecov issues caused by the previous commit (assisted by Nao).
- Brandon: Rewrite the database and set up the question upload endpoint.
- Boudour: Continue development on the Admin Dashboard.
- Oviya: Build the AlgoTime Series UI and implement the question selection filter.
- Nao: Resolve database connection issues and assist Lawrence with Codecov.
- Jackson: Link questions with riddles across the frontend and backend.

***
# During iteration 6 
- it was extremely difficult to meet during the test seasons and then during the breaks we also had very split schedules. We decided to cancel meetings for that iteration and instead do a chat version so everyone could participate on their own time
- we were active on our groupchat and giving updates via text compared to on a voice call
- most of use finished our task on time
- some had a bit more difficulties and had to push their task and requested help

***
# Thursday, January 8th, 2026
**Atendance:** 
Jackson, Lawrence, Nao, Oviya, Constance, Midhurshaan, Julia

**Absent:** 
Cristina, Brandon, Boudour

**Note taker:**
Julia, Lawrence

**Notes:** 
- We looked through our grading scheme from last release to see what we improved on and what we should still improve on.
- Remind everybody that the release is on the 26th of January.

**Action items:** 
- Mid: fix home UI and fix small bugs
- Oviya: Algotime page
- Julia: User profile page
- Jackson: file upload feature
- Lawrence: still working on the coding page
- Cristina: available page based on role, also fix being able to access the home page without logging in (by writing the url)
- Constance: continue on judge0
- Boudour: connect admin dashboard backend to frontend
- Brandon: continue on his task
- Nao: finish edit competition, fix leaderboards

- **Action items for the whole team:**
    - **Jan 17th** finish all our tasks, and we’ll separate tasks for deployment, user testing, and slide recordings
    - Finish all recordings on the **23rd** → we will each do our own separate voice recordings, and Julia will edit the visuals and the sounds together

***
# Sunday, January 18th, 2026
**Atendance:** 
Jackson, Lawrence, Nao, Oviya, Constance, Midhurshaan, Julia, Cristina, Brandon, Boudour

**Absent:** 
Nobody

**Note taker:**
Oviya, Julia

**Notes:** 
- Clarified misunderstandings around AlgoTime session management
- Reviewed bugs from recent merges, mainly path-related issues
- Discussed approach for AlgoTime leaderboard
- Temporary solution: one general leaderboard for all AlgoTime
- Reviewed required changes for Manage Competitions page (Nao’s issue):
- Clicking a competition opens its detail view
- Add Upcoming / Active / Completed status tags next to the title
- Leaderboards should display:
- Top 10 users
- Current user’s position
- One user above and below the current user
- Add pagination for the live leaderboard
- Checked in on everyone’s current tasks and helped unblock major issues
- Discussed deployment strategy for the app and database
- Defined presentation task separation
- Each person records voice memos
- Audio will be compiled with time separation
- Planned user feedback collection via Google Forms

**Action items:** 
- Mid: Assist with application deployment & Create and manage Google Forms for user feedback & Coordinate feedback collection
- Oviya: Support user feedback collection & Review and summarize Google Forms responses
- Julia: Assist with application deployment & Help troubleshoot deployment-related issues
- Jackson: Assist with application deployment & Support testing after deployment
- Lawrence: still working on the coding page
- Cristina: Assist with application deployment & Validate deployment configuration and environment setup
- Constance: continue on judge0
- Boudour: continue on her task
- Brandon: continue on his task
- Nao: Implement updates to the Manage Competitions page: Enable click-to-view competition details & Add Upcoming / Active / Completed status tags & Update leaderboard view (Show top 10 users & Show current user with one rank above and below & Add pagination for the live leaderboard & Address any path-related issues affecting current tasks)

- **Action items for the whole team:**
    - Record and submit voice memo for presentation
    - Ensure recordings follow agreed time separation

Continue reporting blockers during weekly meetings

***
# Saturday, January 4th 2026
**Attendance**
Jackson, Oviya, Midhurshaan, Julia, Cristina, Alex (Stakeholder)

**Absent** 
Brandon, Boudour, Lawrence, Nao, Constance

**Note Taker(s)**
Oviya, Julia

**Notes:** <br>

The meeting was in person with the Stakeholder, where we let Alex test our deployed application while filling out the user feedback Google Form.

**Action items:**  <br>
- Create issues for fixes based on the user feedback gotten from the Google Form (feedback from not only the stakeholder but everybody else as well).


***
# Sunday, February 8th, 2026
**Attendance**
Jackson, Oviya, Midhurshaan, Julia, Cristina, Brandon, Boudour, Lawrence, Nao, Constance

**Absent** 
Constance

**Note Taker(s)**
Oviya, Lawrence

**Notes:** <br>

We talked about what everybody's current task is to finish for the next day (end of iteration 9).
- Lawrence: Competition Dashboard working on it, complete for next iteration, she is working on updating console ui and test cases
- Jackson: `.env` variable issue, he will look into email scheduling issues, Fix create Riddles
- Boudour: Login page issue, requirement for password 
- Tina: Working on refresh token , currently having a race condition issue
- Brandon: working on questions, need to fix the ui, talked about all the fixes 
- Oviya: Algotime name issue 
- Mid: Fixing admin dashboard 
- Constance: Test cases issue


**Action items:**  <br>
- Finish our tasks for the next iteration.


***
# Sunday, February 15th, 2026
**Attendance**
Jackson, Oviya, Midhurshaan, Cristina, Brandon, Lawrence, Nao, Julia

**Absent** 
Constance, Boudour

**Note Taker(s)**
Oviya, Julia

**Notes:** <br>

We talked about what everybody is doing/will do/finished:
- Cristina: fixing end-to-end problems in her issue, will push soon
- Law: starting on submission, will need to discuss with Jackson to update the db. Overall, needs to discuss with many team members
- Brandon: Working on questions 
- Nao : Working on user feedback, setting up to get user clicks and track
- Julia : done the fixing sidebar issues, next task to fix profile
- Oviya : Fix algotime 
- Mid: Fix manage accounts 

Topics we discussed:
- We need to define restrictions for the code feature  (ex: user inputs, test case sizes…)
- Making DB changes to host, we need to keep track of those

**Action items:**  <br>
- Will need to finish all features by March 23rd (iteration 12) to allow the last iteration for us to do fixes if needed, and to focus on documentation.

Create **Github** issues for the following:
- Need to change cursor to a hand when a field is clickable
- Refactor banner to pass comp id
- Move judge0 to railway
- Banner redirecting when opened on phone 
- Need to add the functionality to pass down the owner role to a new owner
- Need to create a new issue for banner when opened on phone 
- Make all input field have a purple highlight
- Need to make all search boxes purple

***
# Sunday, February 22th, 2026
**Attendance**
Oviya, Midhurshaan, Constance, Julia, Lawrence, Nao, Brandon, Jackson

**Absent**
Cristina, Boudour

**Notetaker**
Midhurshaan, Oviya

**Notes** <br>
- Law: finish competitions dashboard, currently working on add submission
- Jackson: Finishing up env task for this week
- Brandon: Finish Object-oriented question support
- Mid: finish manage accounts page refactor
- Oviya: finish up algotime session creation refactor
- Constance: work on attaching test cases to problems
- Constance: change favicon on tab
- Constance & Jackson: Look at hosting judge0 on railway
- Create issue for algotime: edit and delete
- Julia: Investigate the issues with logger
- Plan deadlines for the Poster
- Make issues related to poster presentation and look into what documents are needed to give in 

***
# Sunday, March 1st, 2026
**Attendance**
Oviya, Midhurshaan, Constance, Lawrence, Nao, Jackson, Boudour, Cristina, Brandon<br>
**Absent**
Julia<br>
**Notetaker**
Midhurshaan, Nao, oviya<br>

**Notes** <br>
- Nao will take care of question_instance filling throught question creation and algotime/competition - CANCELED
- Constance will fix the competition page to make the current competition be on top and remove the join button for other events
- We have a leakage (console.log) of a private key - MAKE AN ISSUE
- Julia will check the transferring from light mode to dark mode in the UI
- Mid will take the endpoint fixes 
- Auth fixes will be taken by Cristina (what is default postures)
- Group backend will be taken by jackson
- CI/CD issues will be taken by Nao
- Leaderboard fix so we dont query all user and only top 10 + 3 (user pre, current, post) - nao will check/ refractor check on the frontend
- Fix docker - nao 
- Email issue will be taken by jackson MAYBE
- ERRORS issues will be taken by no one for now 
- Investigate dynamically assigning page redirect to ‘join competition’ button in banner<br>

WORK for this iteration :<br>
- CONSTANCE: attach test case, small ui issues, refactor algotime and competitions
- BRANDON: question feature
- BOUDOUR: preset code feature, she needs to discuss with law 
- JACKSON: Sonarqube issues, coors when creating routing issue 
- NAO: finished her issues, filling question instance
- MID: purple input fields, endpoints issue
- JULIA: will fix dark/light mode, fix central logger, and will do a redirecting banner if opened on phone
- LAW: linking coding pages to events, currently working on it, code constraints 
- OVIYA: edit, delete algotime, coding constraints
- Next week figure out poster 
- TINA: Auth issues, token issue

***
# Sunday, March 8th, 2026
**Attendance**
Oviya, Midhurshaan, Lawrence, Nao, Jackson, Boudour, Cristina,<br>
**Absent**
Brandon, Constance<br>
**Notetaker**
Jackson, Lawrence<br>

**Announcements & General Notes**
- **Iteration Planning:** Issues have been assigned for the next iteration (Iteration 13).
- **Schedule Change:** Iterations will now end on Sundays instead of Mondays (Julia).
- **Upcoming Meeting:** Nao announced a meeting tomorrow with Brandon regarding the `questions` class. Anyone who has questions about this class should attend.
- **Competition Requirements:** Julia confirmed that in the competition, every question must include a riddle (it is a strict 1-to-1 relationship).

**Blockers & Dependencies**
- **PR #252 (Brandon):** Needs SonarQube issues resolved. This is currently **blocking PR #280 (Boudour)** and **blocking Constance**.
- **Issue #51 (Constance):** Constance is currently blocked on this, which in turn is **blocking Lawrence** from finishing Issue #286.

**Individual Updates & Action Items**
- **Brandon:** Needs to update the PR to resolve SonarQube issues for #252.
- **Boudour:** Completed issue #298 (assignment was moved from Cristina to Boudour). Will work on improving error handling with PR #330.
- **Mid:** Moving PR #308 from the backlog into Iteration 11. Reported a bug where an admin is currently able to delete another admin.
- **Constance:** Currently blocked on issue #51 and blocked by PR #252.
- **Cristina:** Will fix the bug reported by Mid where an admin can delete another admin. For the testing environment variables issue, the team advised handling it directly within the CI pipeline instead of using a config file, so she is looking into that.
- **Lawrence:** Finishing issue #286, which will be split into two subtasks due to the dependency on Constance completing issue #51. Teaming up with Nao to speak with stakeholders to figure out pointing calculations. *(Note: Lawrence was unaware of the 1-to-1 question-to-riddle requirement because that discussion happened during a hackathon).*
- **Nao:** Teaming up with Lawrence to speak with stakeholders about the pointing calculations.
- **Oviya:** The code constraint issue will not be completed this iteration; asked the team to clarify if these constraints are actually needed. Noted that owner-related features were not completed. Created a new issue to verify that only 1 instance of an owner exists in the database.
- **Jackson:** Raised questions regarding the feature for uploading questions via JSON to verify if it is functioning correctly. Will join Julia on issue #281 for the poster.
- **Julia:** Assigned to issue #281 for the poster, alongside Jackson.

***
# Sunday, March 15th, 2026
**Attendance**
Oviya, Midhurshaan, Lawrence, Julia, Brnadon, Constance, Jackson<br>
**Absent**
Cristina, Boudour, Nao<br>
**Notetaker**
Brandon, Oviya<br>

**Notes**
- Closed two issues as not planned
- Will not work on custom testcases because it is not a core feature, and it wasn't requested by the stakeholders.

**Individual Updates**
- **Julia**: 
   - Started working on the poster
   - Uses template from professor and some blurbs from our Wiki
   - Need the school VPN for printing the poster
- **Brandon**:
   - Won't come to the poster presentation because of a holiday
   - will help with the printing
   - Question for homepage
- **Constance**:
   - Attaching test cases to problems
   - Spoke with Alex, Brandon and Lawrence
   - Working better than expected
   - Progress, but not enough for a PR
   - Fixing algotime page (dark mode, session names)
- **Lawrence**:
   - Fetching Questions is failing -> Works for Brandon, will sync up to try and see why it's not consistent
   - Merging with the side buttons for AlgoTime will be next PR (not trivial)
   - Language refactor PR has been waiting for review
   - Julia will help with some failing test cases
- **Boudour**:
   - Preset code PR up
- **Oviya**:
   - Working this week on AlgoTime leaderboard
- **Mid**:
   - Working on prettying up the Judge0 UI
   - Tool tip issue 
- **Jackson**:
   - Wiki page 
   - Get riddles and testcases 
- **Nao**:
   - Finishing her last issue

**Action Items**
- Have a mid-week meeting as release is approaching 


***
# Sunday, March 22nd, 2026
**Attendance**
Oviya, Julia, Brandon, Constance, Jackson, Nao, Cristina, Boudour, Lawrence<br>
**Absent**
Mid<br>
**Notetaker**
Constance, Lawrence<br>

**Notes**
- Explanation of the poster presentation
- Discussion of who does what for the release slides

**Individual Updates**
- **Julia**: 
   - We have to reserve something for the plotter -> Cristina and Julia will saty on call afterwards to talk about this
   - Canva is going well
- **Brandon**:
   - Had to fix a few merge conflicts, without issues
   - Checkbox feature is done 
- **Constance**:
   - Attaching test cases to problems => everything is all ready, just need to attach to the API endpoint
   - AlgoTime got worked on in parallel, will be fixed for tomorrow
- **Lawrence**:
   - Working on linking things right now
- **Boudour**:
   - Finished her tasks
   - Will text Lawrence to see if she needs help 
- **Oviya**:
   - Will work on the algotime success/error message
- **Mid**:
   - ManageQuestions and ManageAlgotime is basically done, 
   - Need to add a few skeletons still
- **Jackson**:
   - Databases are created, and filled up
   - Deleted the algotime_id
   - Deployed earlier this week
   - Will finished the eCoNoMiCs WiKi PaGe
- **Cristina**:
   - Will fix tests for the AUTH refactoring soon, should be easy
- **Nao**:
   - Competitions part is done, waiting for AlgoTime Page refactor

**Action Items**
- Will need to test for error messages upon multiple submissions -> We could do a competition between us or with a few friends, no big stress from that
- UPCOMING FRIDAY IS THE LATEST DEADLINE FOR ALL CODE RELATED ISSUES


***
# Thursday, March 26th, 2026
**Attendance**
Oviya, Nao, Cristina, Midhurshaan,Jackson, Alex (Stakeholder)<br>
**Absent**
Julia, Brandon, Constance, Boudour, Lawrence <br>
**Notetaker**
Oviya, Jackson<br>

**Notes**
Showing stakeholder our website to date:
- Owner issues
- Submissions 
- Leaderboard resets 
- Public questions 
- Security for api requests
- Authentication security - can't access endpoints without sign in 

***
# Sunday, March 29, 2026
**Attendance**
Oviya, Nao, Cristina, Midhurshaan, Julia, Brandon, Constance, Jackson, Lawrence <br>
**Absent**
Boudour<br>
**Notetaker**
Nao<br>

**Notes**
- Looked over incomplete issues -> we are on track
- Going over the website to see if we can find any issues
- Any last UI/Bugs to fix
- Discuss overall security

**Individual Updates**
- **Julia**: 
   - Finish editing the presentation video
   - Make sure all wiki pages are updated
- **Brandon**:
   - Finish his issue
   - Look over the ERD that Oviya will make
- **Constance**:
   - Finished her PR so for now she doesn't have anything
   - Might help Cristina with her PR for all the fixes
- **Lawrence**:
   - Finish her pr which fixes coding Area
   - Warning so if user switches pages he doesn't lose all of his work
- **Boudour**:
   - Finished her tasks
   - Will text Lawrence to see if she needs help 
- **Oviya**:
   - Fix Safari issues for input times 
   - Fix ER diagram and update videos
- **Mid**:
   - Small UI fixes PR
- **Jackson**:
   - Finish econ wiki page after all issues are passed
   - Push the last pr to deployment to update the website
- **Cristina**:
   - UI fixes
   - Film the demo tonight
- **Nao**:
   - Fix the email sending so it doesn't break on first bad email

**Action Items**
- Get ready for the poster presentation day

***
# Sunday, April 5, 2026
**Attendance**
Oviya, Nao, Cristina, Midhurshaan, Julia, Constance, Boudour, Brandon <br>
**Absent**
Lawrence, Jackson<br>
**Notetaker**
Julia, Oviya<br>

**Notes**
- Went over what was left and bugs we found
- Cristina will fix admin dashboard
   - owner not being able to see stats
      - Change if statement to include owner
   - Bar graph shows the wrong dates
- Brandon will fix the admin dashboard stats card
   - When comp is done, data is deleted so graphs become empty
   - add a table in the db to store those stats
      - Submissions, number of questions solved, and avg solved time column
- Brandon’s PR is done, needs a review


**Action Items**
- Finalize all of our tasks

# Sunday April 12th
Atendance: Brandon, Constance, Oviya, Midhurshaan, Boudour, Jackson
Absent: Julia, Cristina, Nao, Lawrence
Note taker: Constance 
Notes:
- Went over what is left for the porject
- Went over the structure for 490 and completed the project before the release
- Fixed the upload JSON bug (Brandon)
- Fixed the genAI feature (Jackson's PR)
