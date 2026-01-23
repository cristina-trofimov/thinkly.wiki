> Create a table estimating your costs, eg cloud. If you get free compute, include this in a separate column. <br> If you spend any money, please keep your receipt as well as your visa statement showing that you paid for it. While there is no guarantee of being reimbursed, we will hopefully get around $200 per per project. Please keep receipts and credit card statements for purchases.



This document outlines the current and projected operating costs of the *Thinkly** .
The goal is to keep total recurring expenses **under $50/month mentionned by the stakeholders of SCS Concordia** while maintaining scalability and performance.

##  Monthly Operating Budget
| Ressource | Tool | Instances | Size | Cost/Month | extra info |
| --------- | ----- | -------- | ---- | ---- | -------- |
| FastAPI App Backend | Railway.app services | 1 | 512 MB Ram | 7$ | always on backend |
| Judge0 servers | Railway.app services | 2 | 1024 MB Ram | 7+7*0.04 = 7.28$ | extra instance will only run during competitions (when need more processing power) |
| Postgres DB (railway managed)+ Backend hosting| Railway Managed Database + Deployment| 1 | 5 GB | 5$ | managed will make our life easier |
| frontend Hosting | Netlify | 1 | static hosting | 0 | free tier |
| **Domain (buy + DNS connection)** | GoDaddy  | 1 | .com / .ca | 2.5$ | ~$30/year; connect via DNS to Netlify (frontend), Railway (API), and Brevo (email DomainKey Identified Email so it doesn't go into Junk) |
| **Email Service (notifications + verification)** | Brevo  | 1 | free tier (300 emails/day) | 0$ | used for verification emails, competition reminders, and leaderboard updates, usually 9$ |
| **CI/CD Pipeline** | GitHub Actions + Pytest + Jest + SonarQube + Codecov | 1 | Unlimited (GitHub Student Pack) | 0 | all tools use free tiers; covers automated tests, coverage reports, and quality gates |
| **Domain (extra / backup)** | GoDaddy OR Github Student Pack | 1 | .com / .ca / .me| 1.25$ | can be our staging domain for temporary use or alias|

## Billing & Renewal Tracker

| Service | Renewal Frequency | Next Renewal | Payment Type |
|----------|------------------|---------------|---------------|
| GoDaddy domain | Yearly | - | - |
| Railway (backend + DB + Judge0) | Monthly | - | - |
| Brevo | Monthly (Free tier) | N/A | — |
| Netlify | Free tier | N/A | — |

##  Cost Optimization Notes

- Shut down extra Judge0 instances after contests  
- Use **GitHub Student Developer Pack** → unlimited Actions minutes & free domains [may be used for staging NOT main Thinkly website due to .me restriction]

total = 23.03 PER MONTH

##  Hypothetical Employee or Consultants Fees

The following breakdown estimates how much it would cost if this project were developed by professional consultants or employees in Montréal, rather than by students for a period of 6 months employing average experienced employees.



| Category | Description | Annual Salary (CAD, Montréal) | Hourly Equivalent |
|-----------|--------------|-------------------------------|--------------------|
| **Frontend Development** | React/Next.js app with ShadCN UI components, user dashboard, competition page, and forum integration (2 devs × 6 mo) | [~$110,000](https://www.salaryexpert.com/salary/job/software-engineer-developer/canada/quebec/montreal) × 2 | ~$110,000 | 
| **Backend Development** | FastAPI or Flask API with PostgreSQL, authentication, Judge0 integration, question bank, leaderboard logic, and REST endpoints (2 devs × 6 mo) | [~$110,000](https://www.salaryexpert.com/salary/job/software-engineer-developer/canada/quebec/montreal) × 2 | ~$110,000 | 
| **DevOps & Cloud Engineering** | CI/CD (GitHub Actions), containerization, deployment on Railway, infrastructure management (1 dev × 4 mo) | [~$120,000](https://www.salaryexpert.com/salary/job/devops-engineer/canada/quebec/montreal) | ~$40,000 |
| **UI/UX Design** | Figma mockups, branding, accessibility, and responsive design for Concordia/SCS theme (1 designer × 3 mo) | [~$67,000](https://www.payscale.com/research/CA/Job=UX_Designer/Salary/6af4ca97/Montr%C3%A9al-QC) | ~$16,000 | 
| **Quality Assurance (QA)** | Testing across browsers/devices, bug triage, regression tests, usability sessions (1 QA × 3 mo) | [~$65,000](https://www.payscale.com/research/CA/Job=Quality_Assurance_(QA)_Specialist/Salary/a29cb398/Montr%C3%A9al-QC) | ~$15,000 | 
| **Product Management / Coordination** | Sprint planning, documentation, feature roadmap, coordination with SCS stakeholders (1 manager × 6 mo) | [~$98,000](https://www.payscale.com/research/CA/Job=Senior_Product_Manager/Salary/c0bd2d30/Montr%C3%A9al-QC) | ~$49,000 |
| **Overhead & Contingency (15%)** | Administrative costs, benefits, software licenses, unexpected revisions | — | ~$30,000| 
| **Total Development (6 months)** | **Complete MVP Build (Montréal rates)** | — | ~$325,000| 
---

_Last updated: Nov 05,2025_