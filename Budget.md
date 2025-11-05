> Create a table estimating your costs, eg cloud. If you get free compute, include this in a separate column. <br> If you spend any money, please keep your receipt as well as your visa statement showing that you paid for it. While there is no guarantee of being reimbursed, we will hopefully get around $200 per per project. Please keep receipts and credit card statements for purchases.



This document outlines the current and projected operating costs of the *Thinkly** .
The goal is to keep total recurring expenses **under $50/month mentionned by the stakeholders of SCS Concordia** while maintaining scalability and performance.

##  Monthly Operating Budget
| Ressource | Tool | Instances | Size | Cost/Month | extra info |
| --------- | ----- | -------- | ---- | ---- | -------- |
| FastAPI App Backend | Railway.app services | 1 | 512 MB Ram | 7$ | always on backend |
| Judge0 servers | Railway.app services | 2 | 1024 MB Ram | 7+7*0.04 = 7.28$ | extra instance will only run during competitions (when need more processing power) |
| Postgres DB (railway managed) | Railway Managed Database| 1 | 5 GB | 5$ | managed will make our life easier |
| frontend Hosting | Vercel| 1 | static hosting | 0 | free tier should be good |
| **Domain (buy + DNS connection)** | GoDaddy  | 1 | .com / .ca | 1.25$ | ~$20/year; connect via DNS to Vercel (frontend), Railway (API), and Brevo (email DomainKey Identified Email so it doesn't go into Junk) |
| **Email Service (notifications + verification)** | Brevo  | 1 | free tier (300 emails/day) | 0$ | used for verification emails, competition reminders, and leaderboard updates, usually 9$ |
| **CI/CD Pipeline** | GitHub Actions + Pytest + Jest + SonarQube + Codecov | 1 | Unlimited (GitHub Student Pack) | 0 | all tools use free tiers; covers automated tests, coverage reports, and quality gates |
| **Domain (extra / backup)** | GoDaddy OR Github Student Pack | 1 | .com / .ca / .me| 1.25$ | can be our staging domain for temporary use or alias|

## Billing & Renewal Tracker

| Service | Renewal Frequency | Next Renewal | Payment Type |
|----------|------------------|---------------|---------------|
| GoDaddy domain | Yearly | - | - |
| Railway (backend + DB + Judge0) | Monthly | - | - |
| Brevo | Monthly (Free tier) | N/A | — |
| Vercel | Free tier | N/A | — |

## 🧠 Cost Optimization Notes

- Shut down extra Judge0 instances after contests  
- Use **GitHub Student Developer Pack** → unlimited Actions minutes & free domains [may be used for staging NOT main Thinkly website due to .me restriction]

total = 23.03 PER MONTH

_Last updated: Nov 05,2025_