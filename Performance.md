> What is your plan for making your system performant?

1. Using PostgreSQL as a database; PostgresSQL is a powerful, open-source object-relational database system known for its reliability, robustness, and extensive features, supporting both SQL and JSON data. 
2. Creating an efficient and performant database schema so the data can be added and retrieved quickly
3. Limiting question submissions with a cooldown feature to prevent spamming.
4. Having Horizontal scaling options: we will host Judge0 on separate containers if Railway load grows, the number of instances who are used as judge will grow
5. Using async programming in the backend to handle multiple requests simultaneously. Create microservices for each feature instead of one monolithic app.
6. Storing problem sets in DB and loading it to memory for fast access. If its updated, then refresh the in-memory copy. This way its quick, persisten and flexibility
