> What is your plan for making your system performant?

* Using PostgreSQL as a database; PostgresSQL is a powerful, open-source object-relational database system known for its reliability, robustness, and extensive features, supporting both SQL and JSON data. 
* Creating an efficient and performant database schema so the data can be added and retrieved quickly
* Limiting question submissions with a cooldown feature to prevent spamming.
* Having Horizontal scaling options: we will host Judge0 on separate containers if Railway load grows, the number of instances who are used as judge will grow
* Using async programming in the backend to handle multiple requests simultaneously. Create microservices for each feature instead of one monolithic app.

> maybe smt about caching, nao will come back to it