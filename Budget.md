> Create a table estimating your costs, e.g. cloud. If you get free compute, include this in a separate column.  
> If you spend any money, please keep your receipt as well as your visa statement showing that you paid for it. While there is no guarantee of being reimbursed, we will hopefully get around $200 per project. Please keep receipts and credit card statements for purchases.

# Thinkly – Economic Overview

This document outlines the current and projected operating costs of **Thinkly**.

The goal is to keep total recurring infrastructure expenses **under $50/month, as mentioned by the SCS Concordia stakeholders**, while still maintaining enough scalability and performance for demos, testing, competitions, and final capstone presentations.

---

## Monthly Operating Budget

| Resource | Tool | Instances | Size | Cost/Month | Free Compute / Extra Info |
|----------|------|-----------|------|------------|----------------------------|
| FastAPI App Backend | Railway services | 1 | 1 GB RAM | $5.00 | Always-on backend |
| Judge0 servers | Railway services | 2 | 1024 MB RAM | $7.28 | Extra instance only runs during competitions when more processing power is needed |
| Postgres DB | Railway Managed Database | 1 | 5 GB | $5.00 | Managed DB simplifies maintenance |
| Frontend Hosting | Netlify | 1 | Static hosting | $0.00 | Free tier |
| Domain (main + DNS connection) | GoDaddy | 1 | `.com` / `.ca` | $2.50 | Approx. $30/year; connects to Netlify (frontend), Railway (API), and Brevo (email DNS records) |
| Email Service (notifications + verification) | Brevo | 1 | Free tier (300 emails/day) | $0.00 | Used for verification emails, competition reminders, and leaderboard updates; paid plans start around $9/month |
| CI/CD Pipeline | GitHub Actions + Pytest + Jest + SonarQube + Codecov | 1 | Student/free tiers | $0.00 | Covered by free tiers and GitHub Student Developer Pack |
| Domain (extra / backup) | GoDaddy or GitHub Student Pack | 1 | `.com` / `.ca` / `.me` | $1.25 | Could be used as a temporary staging domain or alias |

### Estimated Recurring Total
**Total = $21.03 to $23.03/month**, depending on whether the backup/extra domain is used and whether the second Judge0 instance is active.

---

## Additional Actual Cost Incurred

For the **final capstone presentation**, an additional infrastructure cost was incurred in order to improve reliability during the demo.

| Item | Reason | Type | Cost |
|------|--------|------|------|
| Railway backend upgrade | Increased backend capacity for capstone presentation/demo stability | One-time additional cost | **$20.00** |

### Actual Short-Term Presentation Period Cost
- **Normal monthly infrastructure cost:** $21.03 to $23.03
- **Additional one-time presentation upgrade:** $20.00
- **Total for the presentation month:** **$41.03 to $43.03**

---

## Billing & Renewal Tracker

| Service | Renewal Frequency | Next Renewal | Payment Type |
|----------|------------------|--------------|--------------|
| GoDaddy domain | Yearly | - | - |
| Railway (backend + DB + Judge0) | Monthly | - | - |
| Brevo | Monthly (Free tier) | N/A | - |
| Netlify | Free tier | N/A | - |

---

## Cost Optimization Notes

- Shut down extra Judge0 instances after contests.
- Use the **GitHub Student Developer Pack** for free CI/CD and possible domain benefits.
- Keep the main Thinkly production website on a stable custom domain rather than relying on temporary student domains.
- Only scale Railway resources temporarily when presentation/demo reliability requires it.

---

# Hypothetical Employee / Consultant Cost Estimate

The following breakdown estimates the cost of developing this project if it were carried out by professional consultants or full-time employees in Montréal.

While the academic capstone spans approximately **8 months**, the actual development effort is not equivalent to full-time industry work. Team members contributed on a part-time basis alongside academic responsibilities, resulting in a lower effective development capacity.

Additionally, certain roles were only required during specific phases of the project. For example, responsibilities such as DevOps and deployment infrastructure were primarily introduced after the initial release milestone, rather than being active throughout the entire timeline.

Taking these factors into account, the estimated professional equivalent effort is closer to **6 months of full-time development**, rather than 6–8 months. This adjusted timeline more accurately reflects the true distribution of workload and role involvement across the project lifecycle.

The salaries information was based on:

https://www.salaryexpert.com/salary/job/software-engineer-developer/canada/quebec/montreal

https://www.salaryexpert.com/salary/job/devops-engineer/canada/quebec/montreal

https://www.payscale.com/research/CA/Job=UX_Designer/Salary/6af4ca97/Montr%C3%A9al-QC

https://www.payscale.com/research/CA/Job=Quality_Assurance_(QA)_Specialist/Salary/a29cb398/Montr%C3%A9al-QC

https://www.payscale.com/research/CA/Job=Senior_Product_Manager/Salary/c0bd2d30/Montr%C3%A9al-QC

| Category | Description | Annual Salary (CAD, Montréal) | Estimated Cost for Project |
|-----------|-------------|-------------------------------|------------------------|
| Frontend Development | React/Next.js app with ShadCN UI, user dashboard, competition page, and forum integration (2 devs × 6 months) | ~$110,000 × 2 | ~$110,000 |
| Backend Development | FastAPI/Flask API with PostgreSQL, authentication, Judge0 integration, question bank, leaderboard logic, and REST endpoints (2 devs × 6 months) | ~$110,000 × 2 | ~$110,000 |
| DevOps & Cloud Engineering | CI/CD, containerization, Railway deployment, infrastructure management (1 dev × 4 months) | ~$120,000 | ~$40,000 |
| UI/UX Design | Figma mockups, branding, accessibility, responsive design (1 designer × 3 months) | ~$67,000 | ~$16,000 |
| Quality Assurance (QA) | Cross-browser/device testing, bug triage, regression testing, usability sessions (1 QA × 3 months) | ~$65,000 | ~$15,000 |
| Product Management / Coordination | Sprint planning, roadmap, stakeholder coordination, and documentation (1 manager × 6 months) | ~$98,000 | ~$49,000 |
| Overhead & Contingency (15%) | Admin costs, benefits, licenses, unforeseen revisions | — | ~$30,000 |
| **Total Development Cost (6 months)** | **Complete MVP Build** | — | **~$325,000** |

---

# Story-Point-Based Economic Allocation

To estimate how much of the total MVP development cost each release represents, the **$325,000** hypothetical development budget is allocated proportionally based on completed story points.

## Story Point Totals by Release

### Release 1 (Iterations 1–4)
- **Iteration 1:** 4 story points completed
- **Iteration 2:** 18 story points completed
- **Iteration 3:** 35 story points completed
- **Iteration 4 – Release 1:** 61 story points completed

**Release 1 total = 118 story points**

---

### Release 2 (Iterations 5–8)
- **Iteration 5:** 27 story points completed
- **Iteration 6:** 43 story points completed
- **Iteration 7:** 17 story points completed
- **Iteration 8 – Release 2:** 58 story points completed

**Release 2 total = 145 story points**

---

### Release 3 / Final Release (Iterations 9–13)
- **Iteration 9:** 24 story points completed
- **Iteration 10:** 68 story points completed
- **Iteration 11:** 63 story points completed
- **Iteration 12:** 80 story points completed
- **Iteration 13 – Release 3:** 93 story points completed

**Release 3 total = 328 story points**

#### Additional tracking for Release 3
- **Iteration 12 cancelled:** 8 story points
- **Iteration 13 still in progress:** 4 story points
- **Iteration 13 in review:** 0 story points counted toward completed delivery in this estimate

Only **completed** story points in the **Done** column are included in the economic allocation below.

---

## Overall Delivered Work

| Release | Completed Story Points |
|---------|------------------------|
| Release 1 | 118 |
| Release 2 | 145 |
| Release 3 | 328 |
| **Total** | **591** |

---

## Cost Per Story Point

**Cost per story point = 325,000 / 591 = ~$549.92 CAD**

**Estimated cost per completed story point = ~$549.92 CAD**

---

## Economic Cost Breakdown by Release

| Release | Iterations Included | Completed Story Points | % of Total Delivered Scope | Estimated Economic Cost |
|---------|---------------------|------------------------|----------------------------|-------------------------|
| **Release 1** | Iterations 1–4 | 118 | 19.97% | **~$64,890** |
| **Release 2** | Iterations 5–8 | 145 | 24.53% | **~$79,738** |
| **Release 3** | Iterations 9–13 | 328 | 55.50% | **~$180,372** |

---

# Detailed Breakdown by Release

## Release 1 (Iterations 1–4)

Release 1 represents the initial foundation of Thinkly: project proposal, architecture, infrastructure setup, documentation, early backend work, CI/CD, UI framework decisions, competition setup, and first-release preparation.

- **Completed story points:** 118
- **Estimated economic value delivered:** **~$64,890 CAD**

### Iteration-by-Iteration Estimate
| Iteration | Completed Story Points | Estimated Economic Cost |
|----------|------------------------|--------------------------|
| Iteration 1 | 4 | ~$2,200 |
| Iteration 2 | 18 | ~$9,899 |
| Iteration 3 | 35 | ~$19,247 |
| Iteration 4 | 61 | ~$33,545 |
| **Total** | **118** | **~$64,890** |

---

## Release 2 (Iterations 5–8)

Release 2 represents the second major delivery phase of Thinkly, focused on feature expansion and product maturity. This includes admin dashboard improvements, AlgoSession creation logic, queues, login/signup UI, profile creation, riddle-lock questions, analytics, deployment work, release 2 presentation preparation, database migration, and question upload/creation improvements.

- **Completed story points:** 145
- **Estimated economic value delivered:** **~$79,738 CAD**

### Iteration-by-Iteration Estimate
| Iteration | Completed Story Points | Estimated Economic Cost |
|----------|------------------------|--------------------------|
| Iteration 5 | 27 | ~$14,848 |
| Iteration 6 | 43 | ~$23,647 |
| Iteration 7 | 17 | ~$9,349 |
| Iteration 8 | 58 | ~$31,895 |
| **Total** | **145** | **~$79,738** |

---

## Release 3 / Final Release (Iterations 9–13)

Release 3 represents the final and largest delivery phase of Thinkly. This phase focused on polishing, reliability, deployment readiness, leaderboard improvements, authentication improvements, AlgoTime improvements, competitions page fixes, security fixes, admin controls, UI/UX fixes, documentation updates, browser compatibility fixes, question management fixes, and final presentation preparation.

It also includes the **additional $20 Railway backend upgrade** incurred to support the capstone presentation and provide better demo stability.

- **Completed story points:** 328
- **Estimated economic value delivered:** **~$180,372 CAD**
- **Additional actual infrastructure cost incurred for presentation readiness:** **$20 CAD**

### Iteration-by-Iteration Estimate
| Iteration | Completed Story Points | Estimated Economic Cost |
|----------|------------------------|--------------------------|
| Iteration 9 | 24 | ~$13,198 |
| Iteration 10 | 68 | ~$37,394 |
| Iteration 11 | 63 | ~$34,645 |
| Iteration 12 | 80 | ~$43,993 |
| Iteration 13 | 93 | ~$51,142 |
| **Total** | **328** | **~$180,372** |

### Release 3 Actual Additional Cost
| Item | Amount |
|------|--------|
| Railway backend upgrade for capstone presentation | **$20.00** |

---

## Notes on Methodology

- This economic estimate is **not actual salary spending**.
- It is a **scope-based valuation** using completed story points as a proxy for delivered engineering effort.
- Only completed items in the **Done** column were included in the release value calculation.
- Cancelled and still in-progress work were tracked separately and excluded from completed release valuation.
- Monthly cloud/infrastructure costs remain low because Thinkly was developed in a student environment using free tiers and discounted tooling.
- The **$20 Railway upgrade** is an **actual additional infrastructure cost**, separate from the hypothetical consultant-based project valuation.

---

_Last updated: Apr 11, 2026_