> Show us the layers in your system and your domain classes. You can also include individual class diagrams in your stories on GitHub
Put in your highlevel arch diagram (ie the major components)
For all existing arch diagrams, please only describe changes in your arch


## Architectural Model

**Presentation Layer:** A JavaScript-based Web UI hosted on Netlify handles the user-facing coding environment, chat, and leaderboards.

**Application Layer:** A core Python API processes business logic via REST and safely dispatches unvalidated user code to isolated, language-specific execution sandboxes (Python, Java, C++, JS/TS).

**Data Storage:** Relational data—including users, problems, test cases, and submissions—is managed securely using PostgreSQL and Supabase.

<img width="450" height="421" alt="image" src="https://github.com/user-attachments/assets/404919d0-6af4-44f3-bb0b-51aede7861c0" />


## MVC Model

Our project is built using a clear, standard structure. We split everything into two main folders: `frontend` and `backend`. This matches the Model-View-Controller (MVC) way of building software. The `frontend` (the View) is what the user sees, built with **React**. The `backend` (the Controller and Model) handles all the data. For the backend, we are currently using **Flask**, but we are migrating to **FastAPI** because it’s fast and more modern. To keep the code clean, we keep the database setup files (**SQLAlchemy** Model logic) separate from the API files (**FastAPI** Controller routes) so they communicate cleanly with each other. This separation helps us manage all our data and business rules effectively.

<img width="429" height="421" alt="image" src="https://github.com/user-attachments/assets/d8a852e8-2f79-4b1f-a34d-774d06e24b1f" />

***

## Domain Model

This diagram illustrates the key entities and relationships that define our system’s core structure.
Since our project is built with a backend framework that doesn’t heavily rely on object-oriented classes, a traditional class diagram isn’t that applicable. Instead, we use a domain model to visually represent the system’s main components and how they interact.
<img width="1633" height="800" alt="image" src="https://github.com/user-attachments/assets/5dec4687-b4bf-4ed3-a8c2-bbc3819ae5eb" />
\* right-click on the image, and then choose "open in a new tab" to see the non-squished image




###  User & Account Management

| Entity | Description |
|---------|--------------|
| **Account** | Stores user credentials and basic profile data such as ID, name, email, and password. |
| **User** | Is an `Account`, representing participants who can interact with problems and competitions. May hold admin privileges (`isAdmin`). |
| **Owner** | Is also an `Account`; represents users with extended administrative rights, such as managing accounts and assigning admin privileges. |

###  Competitions & Leaderboards

| Entity | Description |
|---------|--------------|
| **BaseEvent** | Represents an event that has a start and end time. |
| **AlgotimeSession** | Represents an active, past, or upcoming AlgoTime session that contains multiple questions. |
| **Competition** | Represents an active, past, or upcoming competition that contains multiple questions with a corresponding riddle. |
| **Leaderboard** | Displays rankings and results for all participants in a competition. |
| **FinalScore** | Tracks performance metrics such as position, problems solved, completion time, and total points. |
| **LongTermStatistics** | Tracks all statistics to show in the admin dashboard. |

###  User Participation

| Entity | Description |
|---------|--------------|
| **Problem** | Contains the problem statement, description, and solution files. |
| **Submission** | Records user attempts, including programming language, runtime, memory, and status (e.g., success, compile error). |
| **Participation** | Tracks a user’s performance in a competition, including attempts and completion data. |

###  Catalogs & Enums

| Entity | Description |
|---------|--------------|
| **Catalogs** | Collections organizing system data (`UserCatalog`, `ProblemCatalog`, `LeaderboardCatalog`). |
| **Enums** | Defines fixed categories used throughout the system, such as `CodingLanguage` (Java, Python, C++, C#, etc.) and `SubmissionStatus` (Success, CompileError, etc.). |

###  Questions & Submissions

| Entity | Description |
|---------|--------------|
| **Question Instance** | Links a base event with a question. |
| **User Question Instance** | Links a question instance to a user.  |
| **Submission** | Stores a users submission. |
| **Most Recent Submission** | Logs a users last submission to display later if needed.  |


***


## Flow Diagrams

These diagrams illustrate the main workflows within the system — one from the perspective of a participant and one for an administrator. They outline how users navigate between different parts of the application.


### Participant Flow
This flow diagram shows how a typical user interacts with the platform, from account creation to participating in competitions and viewing results.

<img width="1000" height="650" alt="SOEN490_diagrams-Flow Diagram-participant drawio" src="https://github.com/user-attachments/assets/395a078f-b57d-4e4a-84ee-96978a18ddbf" />

| Step | Description |
|---------|--------------|
| **1. Access Application** | User opens the app and chooses to sign up or log in. |
| **2. Sign Up / Login** | New users register through the **Sign Up** page; existing users log in via the Login page. Failed logins prompt a retry. |
| **3. Home Page** | After logging in, users are redirected to the home page, which serves as the main navigation hub. |
| **4. AlgoTime** | Leads to the workshop area where users can practice solving problems. |
| **5. Competitions Page** | Displays active and upcoming competitions. A countdown is shown if a competition hasn’t started yet. During a live competition, users can solve riddles and coding problems. |
| **6. Leaderboard** | Displays rankings and user scores for ongoing and past competitions. |
| **7. Profile** | Allows users to update personal details and view performance analytics. |


### Admin Flow
This diagram extends the participant flow by including additional functionalities available to administrators, such as managing users, problems, and announcements.

<img width="1000" height="650" alt="SOEN490_diagrams-Flow Diagram drawio (1)" src="https://github.com/user-attachments/assets/c0dfd6df-a042-40f2-a412-3f980a9b34fd" />

| Step | Description |
|---------|--------------|
| **8. Admin Dashboard** | Central hub for performing CRUD (Create, Read, Update, Delete) operations on users and problems, and the ability to schedule emails/announcements to participants. |


***


## ER Diagram

This diagram represents the **relational schema** and ORM model design for the platform’s backend database.  
It captures entities related to **users**, **competitions**, **questions**, and **activity tracking**, as well as relationships for **authentication**, **preferences**, and **stats**.
<img width="2602" height="846" alt="image" src="https://github.com/user-attachments/assets/8dfd278b-2e86-4f02-bdf2-8066e5f58ad9" />
\* right-click on the image, and then choose "open in a new tab" to see the non-squished image

###  User & Authentication Layer

| Entity | Description |
|---------|--------------|
| **UserAccount** | Core table storing platform users. Contains username, email, names, user preferences, password salt, and type (`user`, `admin`, or `owner`). |
| **UserPreferences** | Linked 1-to-1 with User; holds customizable UI settings such as theme, notification toggles, and favourite programming language. |
| **UserSession** | Manages authentication tokens (`jwt_token`), timestamps (`created_at`, `expires_at`), and active session states per user. |

### Question System

| Entity | Description |
|---------|--------------|
| **Question** | The central repository for coding problems. Stores metadata including name, description, media, difficulty level, and audit timestamps. |
| **Tag / QuestionTag** | Provides a categorization system (e.g., "Strings", "Graphs") through a many-to-many relationship to allow for efficient question filtering. |
| **TestCase** | Stores JSON-formatted input and expected output data used to validate user code submissions against specific questions. |
| **Language** | Defines supported programming languages, mapping Monaco Editor IDs to the specific Judge0 IDs used for remote code execution. |
| **QuestionLanguageProperties** | Stores language-specific configurations for each question, such as boilerplate imports, preset classes, and the required starter template code. |
| **Riddle** | Stores logic puzzles (question, answer, and optional files) that must be solved to "unlock" associated coding challenges. |

### Event & Instance Layer

| Entity | Description |
|---------|--------------|
| **BaseEvent** | The parent entity for all scheduled activities. Tracks event name, location, time windows, and submission cooldowns. |
| **Competition** | A specialized event type that includes competition-specific logic, such as riddle cooldown timers and automated email notifications. |
| **AlgoTimeSession** | A specialized event type belonging to an `AlgoTimeSeries`, grouping weekly algorithm sessions under a common series name. |
| **QuestionInstance** | Acts as the bridge between a Question and an Event (Competition or AlgoTime), optionally attaching a Riddle requirement to that specific occurrence. |

### Submission & Performance Tracking

| Entity | Description |
|---------|--------------|
| **UserQuestionInstance** | Tracks a specific user's progress on a question instance, including points earned, riddle completion status, total time spent, and attempt count. |
| **Submission** | Detailed log of every code execution. Captures the Judge0 output (stdout, stderr, memory, runtime), compilation results, and final status. |
| **MostRecentSubmission** | A cache table that stores the latest code snippet and language choice per user per question for quick retrieval during active sessions. |
| **CompetitionLeaderboard** | Aggregates user performance within a specific competition, tracking total score, problems solved, and total time. |
| **AlgoTimeLeaderboard** | Tracks cumulative historical performance across AlgoTime sessions, ranking users by total score and algorithmic proficiency. |


***


## Sequence Diagrams 

These diagrams illustrate the step-by-step interactions between users and the system for key workflows within the web application.


### AlgoTime User Participating at AlgoTime

This sequence shows how a user engages with the AlgoTime workshotmode, from logging in to submitting solutions.

<img width="500" height="600" alt="SOEN490_diagrams-Sequence Diagram-AlgotimeUserInAlgotime drawio" src="https://github.com/user-attachments/assets/b3f11b34-517d-4a4c-8c7b-53df8016f452" />

| Step | Description |
|---------|--------------|
| **1. Login** | The user provides login credentials to the system, and the system displays the **Home Page** dashboard after successful authentication. Questions are displayed on the dashboard for the user. New questions appear during AlgoTime. |
| **2. Question Selection** | The user selects and clicks on a question, and the system opens the coding view for it. |
| **3. Question Submission** | The user submits a solution to the question. If the solution is a success, the system returns to the user their statistics and a place on the leaderboard. Otherwise, the system returns an error message. |


### Admin Manipulating a Question

This sequence demonstrates how an administrator manipulates questions in the system.

<img width="500" height="600" alt="SOEN490_diagrams-Sequence Diagram-AdminManipulatingQuestion drawio" src="https://github.com/user-attachments/assets/6f77db5c-cd6a-4d0d-a284-5765592a72cc"/>

| Step | Description |
|---------|--------------|
| **1. Login** | The admin provides login credentials to the system, and the system displays the **Home Page** with an option to navigate to the **Admin Dashboard** tab after successful authentication. |
| **2. Manage Questions** | The admin navigates to the **Admin Dashboard** and clicks on the link to manage questions, where the system presents the list of existing questions. |
| **3. Question Creation** | The admin clicks on the **new** button and fills out the form that the system presents to them. When done, the admin clicks on save, and the system redirects them to the page with the list of existing questions. |
| **4. Question Manipulation Options** | The admin clicks on the three dots button, opening the action menu to manipulate questions. The system presents the choices to modify, delete, add to a competition, and add to the bank of questions in an AlgoTime workshop. |


### User Starting a Competition

This sequence outlines the workflow when a user joins and participates in a live competition.

<img width="500" height="650" alt="SOEN490_diagrams-Sequence Diagram-UserStartingComp drawio" src="https://github.com/user-attachments/assets/cb79f0ab-af19-40f2-9aae-993f03fd47bb" />

| Step | Description |
|---------|--------------|
| **1. Login** | The user provides login credentials to the system, and the system displays the **Home Page**. If it is not competition time, the page will display the next available competition time. Otherwise, the page will display a button to join the competition. |
| **2. Start Competition** | The user clicks to start a competition, and the system displays a riddle for the user to solve before proceeding with the competition. |
| **3. Solve Riddles** | The user solves the riddle and submits a solution. If it is a success, the system will display positive feedback, and the user can proceed to the competition questions if there are no more riddles left. Otherwise, the user will receive an error and will have to retry. |
| **4. Solve Questions** | The user solves a question and submits a solution. The result is similar to solving riddles. If the solution is correct, the system displays the next question if there is one. When done with all questions, the system displays positive feedback. |


### Admin Publishing a Competition

This sequence shows how an administrator creates and publishes a new competition for users to join.

<img width="500" height="600" alt="SOEN490_diagrams-Sequence Diagram-AdminPublishingComp drawio" src="https://github.com/user-attachments/assets/57d0f857-4f7f-450a-919a-9f37f41a8ec4" />

| Step | Description |
|---------|--------------|
| **1. Login** | The admin provides login credentials to the system, and the system displays the **Home Page** with an option to navigate to the **Admin Dashboard** tab after successful authentication. |
| **2. Manage Competitions** | The admin navigates to the **Admin Dashboard** and clicks on the link to manage competitions, where the system presents the list of existing competitions. |
| **3. Competition Creation** | The admin clicks on the **new** button and fills out the form that the system presents to them, which includes fields such as the duration, description, start time, end time, email content, and questions to select. When done, the admin clicks on preview, and the system shows a summary of the competition details, along with the email to be sent. The admin can then click to publish, and the system will let them know that it has been published. |

### Past Diagrams 
## Domain Model 
<img width="1000" height="550" alt="SOEN490_diagrams-Domain Model drawio" src="https://github.com/user-attachments/assets/5057fc27-460f-4506-82a3-13cc45a161e6" />
## ER Diagram 
Second iteration
<img width="1532" height="891" alt="image" src="https://github.com/user-attachments/assets/58e01d51-ba34-49f6-b424-68600161c9a3" />
First iteration
<img width="6650" height="800" alt="ORM model" src="https://github.com/user-attachments/assets/5bab1723-ae85-46ae-afe1-688676010628" />