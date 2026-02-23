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

12. Riddles & Object Hosting 
 Research Findings: PostgreSQL, Object Storage, and Storage Selection

# 1. PostgreSQL vs Object Storage

# PostgreSQL
PostgreSQL is a relational database designed for **structured data**, such as:
- Questions
- Riddles
- Competitions
- Users
- Metadata and relationships

It is **not optimized** for storing large binary or textual assets.

#### Limitations when storing files/text-assets in PostgreSQL
- **Database bloat** (rows become oversized)
- **Expensive storage** (cloud DB storage costs are high)
- **Slow queries & backups**
- **Increased I/O usage**
- **Harder migrations and slower replication**

### Object Storage
Object storage (S3, R2, Supabase Storage) is designed for:
- Large text assets
- Images
- Audio
- PDFs
- Static content

#### Benefits
- **Cheap** per GB  
- **Highly scalable**  
- **Fast** retrieval  
- **CDN-backed**  
- **Ideal for app assets**  
- Database only stores the **reference path**, not the file

---

## 2. Cloudflare R2 vs Supabase Storage

### Cloudflare R2

**Pros**
- First 10GB free  
- Zero egress fees  
- S3-compatible  
- Very cheap at large scale  

**Cons**
- No built-in auth or user permissions  
- Requires backend logic to secure files  
- No visual dashboard for managing assets  
- Not tightly integrated with relational data

---

### Supabase Storage

**Pros**
- Clean dashboard for browsing, uploading, and managing files  
- Built-in **Postgres Auth** integration  
- Public and private buckets  
- **Signed URLs** for controlled access  
- Simple file API for web/mobile apps  
- Ideal for application-level assets

**Cons**
- Small egress cost after free tier  
- Slightly higher cost than R2 for massive-scale workloads

---

## 3. Conclusion

### We Require Object Storage
PostgreSQL alone cannot handle file or large text storage efficiently.  
Object storage is necessary for:
- Scaling
- Cost control
- Performance
- Simplifying backups and migrations

### We Will Use **Supabase Storage**
Supabase is the best fit because:
- It integrates easily with our existing Railway PostgreSQL  
- It minimizes backend work  


Cloudflare R2 is cheaper, but Supabase offers better **integration** for our use case.

## R3 – Why We Chose PostHog for Deployment Metrics

To compete for the Deployment Award, we needed **verifiable numerical evidence** of:

- How many users used the platform  
- What type of users they were  
- Which features they interacted with  
- How users progressed through key workflows  

Basic server logs were insufficient because they only show raw requests and do not provide structured behavioral insights.

---

### Why We Selected PostHog

We chose PostHog because it enabled precise, measurable deployment validation.

#### 1. Accurate User Tracking

PostHog allowed us to:

- Track total registered users  
- Measure daily and monthly active users  
- Monitor peak usage during competitions  
- Segment users by properties (e.g., student type)

This gave us concrete numbers to demonstrate real-world adoption.

---

#### 2. Event-Based Feature Tracking

We implemented custom events such as:

- `problem_started`
- `problem_submitted`
- `competition_joined`
- `leaderboard_viewed`

This allowed us to:

- Quantify which features were clicked  
- Measure usage frequency per feature  
- Identify the most and least used components  
- Provide exact statistics for feature engagement  

---

#### 3. Funnel & Workflow Analysis + Structured Feedback

PostHog’s funnel analysis enabled us to track:

- How many users start a problem  
- How many submit  
- How many complete successfully  
- Where users drop off  

To complement behavioral data, we collected qualitative feedback using **Google Forms**.

We assigned structured tasks to friends and family (e.g., “Join a competition,” “Solve a problem,” “View leaderboard”) and asked them to complete a Google Form reporting:

- Ease of navigation  
- Confusing steps  
- Bugs encountered  
- Overall experience rating  

We then cross-referenced their feedback with PostHog event data to:

- Confirm friction points  
- Prioritize frequently occurring issues  
- Validate whether design changes improved workflow completion rates  

---

### Conclusion

By combining PostHog’s quantitative analytics with Google Forms’ qualitative feedback, we were able to:

- Provide numerical proof of deployment scale  
- Demonstrate real feature engagement  
- Identify usability bottlenecks  
- Incorporate measurable, data-driven improvements into design and implementation  

This ensured our deployment was not only large in scale but also validated through structured user evidence.
