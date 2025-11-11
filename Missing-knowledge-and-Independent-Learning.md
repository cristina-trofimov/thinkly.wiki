> What knowledge were you missing? How did you acquire the knowledge?
1. As a team we need to learn about system architecture and different cloud services. 
- Nao did an in depth research and then presented her findings to the rest of the team. See [issue #6](https://github.com/cristina-trofimov/thinkly/issues/6) for details.

2. Docker & Code Execution Sandboxing
- None of us had prior Docker experience, so we learned how containers isolate environments, which is critical for safely executing user code (Judge0). 
- Used the official documentation (https://docs.docker.com/get-started/docker-overview/?utm_source=chatgpt.com) and watching a crash course to quickly understand how to use it (https://www.youtube.com/watch?v=pg19Z8LL06w&t=174s)

3. Design
- We researched similar competitive programming platforms to model Thinkly’s interface and experience.
- Analyzed LeetCode, HackerRank, and CodeSignal for layout, problem workflows, and leaderboard design.

4. Budget Plannign & Cloud Pricing
- We had to research pricing models for hosting services (Railway, Vercel, PostgreSQL storage).
- Used official pricing calculators and compared free tiers to estimate a realistic monthly cost under $50.

5. Release Strategy & CI/CD Workflow
- Needed to understand structured release cycles (alpha, beta, production) and how to tag versions for stakeholders.
- Used https://www.harness.io/blog/lifecycle-software-releases-explained and a short video (https://www.youtube.com/watch?v=D3W66tfYGuc)

6. Legal & Ethical Considerations
- Needed knowledge about privacy, data encryption, and fair use laws in educational platforms.
- Read Concordia’s data handling policies (https://www.concordia.ca/it/security/privacy/data-protection.html) and OWASP guidelines for ethical web app development (https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)

7. Naming Conventions & Best Coding Practices
- to create naming convention wiki pages Boudour researched and decided to choose PEP8 (https://peps.python.org/pep-0008/), Airbnb React style guide (https://airbnb.io/javascript/react/), and SQL best practices for clarity and maintainability (https://www.metabase.com/learn/sql/working-with-sql/sql-best-practices) due to popularity and ease of use of each of these convention styles.

8.Risk Assessment & Mitigation Planning
- We werre missing concrete real life understanding of mitigation planning 
- Reasearched IEEE standards (https://people.eecs.ku.edu/~hossein/Teaching/Stds/1540.pdf?utm_source=chatgpt.com) and ATLASSIAN risk mitigation page (https://www.atlassian.com/work-management/project-management/risk-mitigation)

9. Diversity & Accessibility Principles
-  Studied WCAG 2.1's (https://www.w3.org/TR/WCAG21/) accessibility standars and looked at some popular inclusive UI design (https://www.eleken.co/blog-posts/design-that-benefits-everyone-top-5-inclusive-design-examples)

10. Performance Enhancement Techniques
- Brandon researched different techniques to mitigate slowdowns due to increases in load during competitions and large AlgoTime sessions.
  - Looked at backend caching with Redis
  - Looked at Asynchronous Job Queue with Celery

11. integration of Google authentification
- Cristina looked into different sources on the correct process to integrate Google authentification with our app
    - The main source was this vide : https://www.youtube.com/watch?v=4ExQYRCwbzw
    - Some missing points were completed in this article : https://blog.futuresmart.ai/integrating-google-authentication-with-fastapi-a-step-by-step-guide
