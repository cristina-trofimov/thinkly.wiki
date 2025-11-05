## Domain Model
<img width="1000" height="550" alt="SOEN490_diagrams-Domain Model drawio" src="https://github.com/user-attachments/assets/5057fc27-460f-4506-82a3-13cc45a161e6" />

> Since our project uses Flask, which is a backend framework that doesn’t rely on object-oriented classes, a class diagram isn’t very applicable to our project. Instead, we created a domain model to represent our system.

Our domain model represents the main entities and relationships in our system. It focuses on how users interact with problems, submissions, and competitions.

* **Account / User / Owner:**
The `Account` class stores basic user information such as ID, name, email, and password. Each `User` is associated with an account and may have admin privileges (`isAdmin`). The `Owner` class inherits from `Account`, representing users with additional permissions (e.g., managing all accounts and giving admin privileges).

* **Competition and Leaderboard:**
A `Competition` contains multiple `Problems` and is linked to a `Leaderboard`. The leaderboard displays results for all participants, with each entry represented by a `FinalScore` (including position, problems solved, completion time, and points).

* **Problems and Submissions:**
Each `Problem` has a description and a solution file. Users can submit their solutions through `Submissions`, which record details such as the coding language used, runtime, memory, and submission status (e.g., success or compile error).

* **Participation:**
The `Participation` entity tracks each user’s activity in a competition, including completion time, number of attempts, and memory usage.

* **Catalogs and Enums:**
`UserCatalog`, `ProblemCatalog`, and `LeaderboardCatalog` organize collections of users, problems, and leaderboards. Enums like `CodingLanguage` (Java, Python, C++, C#) and `SubmissionStatus` (Success, CompileError) define fixed categories used throughout the system.

***

## Flow Diagrams
<img width="1000" height="650" alt="SOEN490_diagrams-Flow Diagram-participant drawio" src="https://github.com/user-attachments/assets/395a078f-b57d-4e4a-84ee-96978a18ddbf" />

This flow diagram illustrates the main user interactions within the system, as a participant, from signing up or logging in to participating in activities like solving problems or viewing results.

The process begins when the user opens the application. The system first checks if the user already has an account. If no, the user proceeds to the **Sign Up page**, where they create an account. Once the account is successfully created, they can continue to log in. Otherwise, the user moves directly to the **Login page**. If the login attempt fails, they are prompted to try again. Successful login leads to the Home Page. From the **Home Page**, the user can access four pages: 
* **AlgoTime**, which leads to the workshop area where users can solve practice problems, 
* **Competitions Page**, which shows available competitions (If it’s not yet competition time, the system displays a countdown timer. If the competition is live, the user can start solving the riddle, then the coding question.
* **Leaderboard**, which displays user rankings and scores.
* **Profile**, which allows users to view or edit their credentials and view their analytics.

<img width="1000" height="650" alt="SOEN490_diagrams-Flow Diagram drawio (1)" src="https://github.com/user-attachments/assets/c0dfd6df-a042-40f2-a412-3f980a9b34fd" />

The flow diagram for the admin follows a similar structure to the user flow diagram. However, it includes additional functionalities specific to admins.

Admins have access to an additional page:
* **Admin Dashboard**, which provides CRUD (Create, Read, Update, Delete) operations for managing both participants and problems. They can also manage email announcements through that page.

***

## ER Diagram

This diagram represents the **relational schema** and ORM model design for the platform’s backend database.  
It captures entities related to **users**, **competitions**, **questions**, and **activity tracking**, as well as relationships for **authentication**, **preferences**, and **stats**.

<img width="6650" height="800" alt="ORM model" src="https://github.com/user-attachments/assets/5bab1723-ae85-46ae-afe1-688676010628" />

---

##  User & Authentication Layer

| Entity | Description |
|---------|--------------|
| **User** | Core table storing platform users. Contains username, email, names, user preferences, password salt, and type (`user`, `admin`, or `owner`). |
| **UserPreferences** | Linked 1-to-1 with User; holds customizable UI settings such as theme, notification toggles, and favourite programming language. |
| **Session** | Manages authentication tokens (`jwt_token`), timestamps (`created_at`, `expires_at`), and active session states per user. |

---

## Question System

| Entity | Description |
|---------|--------------|
| **BaseQuestion** | Base model for all questions. Includes basic information such as title, description, media, difficulty (`easy`, `medium`, `hard`), and solution fields. |
| **QuestionTag** | Stores tags associated with each question for topic categorization, meant for filterization. |
| **QuestionSet** | Groups all questions together [question bank] then separated into (e.g., weekly sets, themed challenges, comeptition questions). |
| **algo_question_set** | Many-to-many junction linking algorithm questions to question sets. |
| **AlgoTimeQuestion** | Extends `BaseQuestion` for “AlgoTime” mode questions, tracking a base score value. |

---

## Competition Layer

| Entity | Description |
|---------|--------------|
| **Competition** | Represents a coding competition event. Includes fields like name, location, date, start/end times, and cooldown. |
| **CompetitionQuestion** | Links specific questions to a competition, with a base score per question. |
| **Participation** | Tracks user particpation per competition. |
| **CompetitionQuestionStats** | Logs user metrics for analytics such as attempts, completion status, and scores. |
| **UserResult** | Aggregates total score and rank per user in each competition. |
| **Scoreboard** | Similar to `UserResult` but designed for leaderboard updates. |
| **UserCooldown** | Manages per-user cooldowns after submissions (e.g., preventing repeated spam submissions). |

---

## Performance Tracking

| Entity | Description |
|---------|--------------|
| **UserAnswer** | Stores each user’s submission text and timestamp per question. |
| **UserAlgoTimeStats** | Tracks per-user performance for AlgoTime mode: number of attempts, best time, completion state, and awarded score. |

---




***

## Sequence Diagrams 
<img width="742" height="3512" alt="image" src="https://github.com/user-attachments/assets/d62865d1-d0b5-4aa3-8e2e-ed71ae4bcae4" />

