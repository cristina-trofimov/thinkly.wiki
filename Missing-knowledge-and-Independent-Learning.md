> What knowledge were you missing? How did you acquire the knowledge?
1. As a team we need to learn about system architecture and different cloud services. 
- Nao did an in depth research and then presented her findings to the rest of the team. See [issue #6](https://github.com/cristina-trofimov/thinkly/issues/6) for details. Knowledge was acquired by using resources such as Youtube, StackOverflow, LLMs, the cloud services' websites and comparing the results.

2. Self-hosting
- Constance looked into self-hosting our own server (for Judge0) and linking it to a domain name so that it is accessible from anywhere on the internet via CLoudFlare. Knowledge was acquired through the CloudFlare website and online tutorials/videos.

3. Design
- We were missing knowledge on how coding website such as Leetcode CodeChef, etc. really worked in the backscenes. We analyzed LeetCode, HackerRank, and CodeSignal for layout, problem workflows, and leaderboard design.

4. Budget Planning & Cloud Pricing
- We had to research pricing models for hosting services (Railway, Vercel, PostgreSQL storage).
- Used official pricing calculators and compared free tiers to estimate a realistic monthly cost under $50.

5. Release Strategy & CI/CD Workflow
- Needed to understand structured release cycles (alpha, beta, production) and how to tag versions for stakeholders.
- Used https://www.harness.io/blog/lifecycle-software-releases-explained and a short video (https://www.youtube.com/watch?v=D3W66tfYGuc)

6. Legal & Ethical Considerations
- Needed knowledge about privacy, data encryption, and fair use laws in educational platforms.
- Read Concordia’s data handling policies (https://www.concordia.ca/it/security/privacy/data-protection.html) and OWASP guidelines for ethical web app development (https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/)

7.Risk Assessment & Mitigation Planning
- We werre missing concrete real life understanding of mitigation planning 
- Reasearched IEEE standards (https://people.eecs.ku.edu/~hossein/Teaching/Stds/1540.pdf?utm_source=chatgpt.com) and ATLASSIAN risk mitigation page (https://www.atlassian.com/work-management/project-management/risk-mitigation)

8. Performance Enhancement Techniques
- Brandon researched different techniques to mitigate slowdowns due to increases in load during competitions and large AlgoTime sessions.
  - Looked at backend caching with Redis
  - Looked at Asynchronous Job Queue with Celery

9. Integration of Google authentification
- Cristina looked into different sources on the correct process to integrate Google authentification with our app
    - The main source was this video : https://www.youtube.com/watch?v=4ExQYRCwbzw
    - Some missing points were completed in this article : https://blog.futuresmart.ai/integrating-google-authentication-with-fastapi-a-step-by-step-guide

10. Storage Architecture
- We were missing knowledge on architecture of storage. We compared solutions with some forums, tutorials, videos found online.

11. Deployment Metrics
- We needed verifiable numerical evidence: how many users engaged with the platform, which features they used, and how they progressed through key workflows. Basic server logs only show raw requests — they don't provide structured behavioural insights. We therefore learned to use PostHog.