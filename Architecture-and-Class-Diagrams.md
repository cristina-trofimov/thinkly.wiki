## Domain Model
<img width="1226" height="730" alt="SOEN490_diagrams-Domain Model drawio" src="https://github.com/user-attachments/assets/5057fc27-460f-4506-82a3-13cc45a161e6" />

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

## Flow Diagrams
<img width="1111" height="819" alt="image" src="https://github.com/user-attachments/assets/6ea8b3d9-55a4-4825-a8bd-a35b6d146abe" />
<img width="1786" height="852" alt="image" src="https://github.com/user-attachments/assets/edcb811a-4f15-4846-811e-1abf8acda25b" />

## ER Diagram
<img width="550" height="240" alt="image" src="https://github.com/user-attachments/assets/ca193b78-1c4c-4816-8431-a4145a31fe7b" />

## Sequence Diagrams 
<img width="742" height="3512" alt="image" src="https://github.com/user-attachments/assets/d62865d1-d0b5-4aa3-8e2e-ed71ae4bcae4" />

