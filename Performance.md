> What is your plan for making your system performant?

*The following solutions are how we will make our system more performant.*

| **#** | **Description** |
|:------:|-----------------|
| **1** | Using PostgreSQL as a database; PostgreSQL is a powerful, open-source object-relational database system known for its reliability, robustness, and extensive features, supporting both SQL and JSON data. |
| **2** | Creating an efficient and performant database schema so the data can be added and retrieved quickly. |
| **3** | Limiting question submissions with a cooldown feature to prevent spamming. |
| **4** | Using async programming in the backend to handle multiple requests simultaneously. Create microservices for each feature instead of one monolithic app. |
| **5** | Storing problem sets in DB and loading them to memory for fast access. If it's updated, then refresh the in-memory copy. This way it's quick, persistent, and flexible. |