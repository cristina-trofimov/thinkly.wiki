> You should also have a deployment diagram and release strategy. You should also have a deployment plan and record.  
> Release to stakeholder (at each signoff)  
> Release to family and friends (get them to try it out)  
> Alpha release (release to stakeholder’s trusted clients)  
> Beta release (wider but still limited to a set of early users)  
> Full release (only exceptional teams will have a general release, but everyone should have a plan for the stakeholder to go forward with)

# Infrastructure Overview

## Hosting Environments

| Environment  | Frontend                   | Backend                   | Database             | Judge0           | Purpose                                      |
|-------------|----------------------------|----------------------------|----------------------|------------------|----------------------------------------------|
| Development | Local (npm dev)           | Local                     | Local PostgreSQL     | Local Docker     | Developer testing                            |
| Staging     | Netlify Branch Deploy     | Railway.app (staging)     | Railway PostgreSQL   | Railway Container| Pre-production & user acceptance testing     |
| Production  | Netlify                  | Railway.app (production)  | Railway PostgreSQL   | Railway Container| Live application ready for use               |

## Environment Variables Management


### Frontend (Netlify)
```
DATABASE_URL=redacted
GOOGLE_CLIENT_ID=redacted
BREVO_API_KEY=redacted
DEFAULT_SENDER_EMAIL=redacted
DEFAULT_SENDER_NAME=redacted
VITE_SUPABASE_URL=redacted
VITE_SUPABASE_ANON_KEY=redacted
VITE_PUBLIC_POSTHOG_KEY=redacted
VITE_PUBLIC_POSTHOG_HOST=redacted
VITE_BACKEND_URL=redacted
```


### Backend (Railway)
```
DATABASE_URL=redacted
GOOGLE_CLIENT_ID=redacted
BREVO_API_KEY=redacted
DEFAULT_SENDER_EMAIL=redacted
DEFAULT_SENDER_NAME=redacted
SUPABASE_URL=redacted
SUPABASE_ANON_KEY=redacted
JUDGE0_URL=redacted
JWT_SECRET_KEY=redacted
```
# Deployment History (Railway) 

| # | Date & Time | Status | Commit Hash | Message |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 2026-04-13 00:20:51 | **SUCCESS** | `8c1eb71` | Remove outdated database population and schema update scripts |
| 2 | 2026-04-12 23:50:39 | REMOVED | `85e04df` | Update GenAIHint for coding question generation |
| 3 | 2026-04-12 23:40:19 | REMOVED | `4100f8f` | Add test case handling in get_question_from_request |
| 4 | 2026-04-11 19:19:56 | REMOVED | `867113e` | Fix google auth issue & owner dashboard bugs |
| 5 | 2026-04-11 19:17:13 | REMOVED | `2681365` | Add QuestionsGenerativeAITooltipButton component |
| 6 | 2026-04-03 16:51:12 | REMOVED | `ecd3a1a` | Adjust minor UI/UX issues |
| 7 | 2026-04-02 17:46:30 | REMOVED | `0b4e4c8` | Revert to using GoogleLogin |
| 8 | 2026-04-02 14:22:02 | REMOVED | `0b4e4c8` | Revert to using GoogleLogin |
| 9 | 2026-04-02 14:13:55 | REMOVED | `0b4e4c8` | Revert to using GoogleLogin |
| 10 | 2026-04-02 14:09:58 | REMOVED | `0b4e4c8` | Revert to using GoogleLogin |
| 11 | 2026-04-02 12:50:30 | REMOVED | `0b4e4c8` | Revert to using GoogleLogin |
| 12 | 2026-04-02 05:40:23 | REMOVED | `0b4e4c8` | Revert to using GoogleLogin |
| 13 | 2026-04-02 04:54:32 | REMOVED | `3b72840` | Fix google sign in button UI |
| 14 | 2026-04-02 03:59:22 | REMOVED | `86e7f2c` | Fix refresh token & time display |
| 15 | 2026-04-02 01:25:11 | REMOVED | `352bc2a` | Fix judge0 submission |
| 16 | 2026-04-01 19:07:23 | REMOVED | `9e5b44a` | Fix skeleton loading states |
| 17 | 2026-03-30 15:17:54 | REMOVED | `fa56f5e` | Fix ManageQuestions skeleton |
| 18 | 2026-03-30 04:31:31 | REMOVED | `a459cea` | Quick fix |
| 19 | 2026-03-30 03:03:49 | REMOVED | `ecd3a1a` | Adjust minor UI/UX issues |
| 20 | 2026-03-30 02:58:02 | REMOVED | `ecd3a1a` | Adjust minor UI/UX issues |
| 21 | 2026-03-30 02:34:24 | REMOVED | `9437393` | Merge remote-tracking branch 'origin' into hosting |
| 22 | 2026-03-30 02:27:10 | REMOVED | `ecd3a1a` | Adjust minor UI/UX issues |
| 23 | 2026-03-30 01:33:46 | REMOVED | `97c0066` | Fix email_scheduler.py |
| 24 | 2026-03-29 21:01:37 | REMOVED | `9437393` | Merge remote-tracking branch 'origin' into hosting |
| 25 | 2026-03-29 18:58:18 | REMOVED | `461361b` | Fix Calendar Display Safari |
| 26 | 2026-03-25 03:20:54 | REMOVED | `9437393` | Merge remote-tracking branch 'origin' into hosting |
| 27 | 2026-03-25 03:17:56 | REMOVED | `30d14c7` | Testcase api |
| 28 | 2026-03-25 02:48:18 | REMOVED | `6b273ce` | Implement global authentication middleware for backend security |
| 29 | 2026-03-25 02:36:51 | REMOVED | `9437393` | Merge remote-tracking branch 'origin' into hosting |
| 30 | 2026-03-25 02:36:38 | REMOVED | `6b273ce` | Implement global authentication middleware for backend security |
| 31 | 2026-03-25 02:34:25 | REMOVED | `9437393` | Merge remote-tracking branch 'origin' into hosting |
| 32 | 2026-03-22 19:51:20 | REMOVED | `9437393` | Merge remote-tracking branch 'origin' into hosting |
| 33 | 2026-03-22 19:09:08 | REMOVED | `f9e4b95` | Fix Dockerfile to correctly copy requirements.txt |
| 34 | 2026-03-22 18:21:03 | REMOVED | `ca08e63` | Refactor judge0 |
| 35 | 2026-02-28 21:34:19 | REMOVED | `ca08e63` | Refactor judge0 |
| 36 | 2026-02-18 03:05:17 | REMOVED | `ca08e63` | Refactor judge0 |
| 37 | 2026-02-15 22:59:48 | REMOVED | `ca08e63` | Refactor judge0 |
| 38 | 2026-02-15 22:23:52 | REMOVED | `ca08e63` | Refactor judge0 |
| 39 | 2026-02-15 22:19:50 | REMOVED | `ca08e63` | Refactor judge0 |
| 40 | 2026-02-06 02:12:38 | REMOVED | `de59906` | Sidebar UI enhancement |
| 41 | 2026-02-05 20:49:37 | REMOVED | `de59906` | Sidebar UI enhancement |
| 42 | 2026-02-04 00:24:47 | REMOVED | `de59906` | Sidebar UI enhancement |
| 43 | 2026-02-03 17:17:48 | REMOVED | `c5b463a` | Code editor |
| 44 | 2026-02-03 17:04:49 | REMOVED | `39a3206` | Resolve safari issues |
| 45 | 2026-01-31 20:08:49 | REMOVED | `0f92a42` | Fix CORS |
| 46 | 2026-01-27 03:11:50 | REMOVED | `c309d4b` | Added pool_pre_ping |
| 47 | 2026-01-27 02:50:25 | REMOVED | `c309d4b` | Added pool_pre_ping |
| 48 | 2026-01-27 02:13:26 | REMOVED | `6efdedc` | Adding coverage to sonarqube |
| 49 | 2026-01-27 02:09:26 | REMOVED | `6efdedc` | Adding coverage to sonarqube |
| 50 | 2026-01-27 01:52:09 | REMOVED | `1fabf86` | Fix deep link 404 |
| 51 | 2026-01-25 21:43:19 | REMOVED | `6efdedc` | Adding coverage to sonarqube |
| 52 | 2026-01-25 15:12:25 | REMOVED | `1083303` | Fixing sonar exclusions |
| 53 | 2026-01-25 06:00:17 | REMOVED | `e95c9bd` | Fixing sonar exclusions |
| 54 | 2026-01-25 05:44:23 | REMOVED | `3e40298` | Fixing sonar issues |
| 55 | 2026-01-25 05:32:15 | REMOVED | `0860512` | Fixing sonar issues |
| 56 | 2026-01-25 05:18:33 | REMOVED | `46db47f` | Fixing sonar exclusions |
| 57 | 2026-01-25 04:59:57 | REMOVED | `a4a7b74` | Solve low severity sonarqube issues |
| 58 | 2026-01-25 04:41:23 | REMOVED | `b53f22d` | Fixing sonar issues |
| 59 | 2026-01-25 03:30:17 | REMOVED | `f5a34d7` | Fixing sonar issues |
| 60 | 2026-01-25 02:44:34 | REMOVED | `022cccf` | Fixing sonar issues |
| 61 | 2026-01-25 02:27:07 | REMOVED | `f036131` | Fixing sonar issues |
| 62 | 2026-01-25 01:18:22 | REMOVED | `f1d9cae` | Solve high severity Sonarqube issues |
| 63 | 2026-01-24 18:49:55 | REMOVED | `06e9897` | Fixing SonarQube Issues |
| 64 | 2026-01-24 17:19:36 | REMOVED | `f3ea7c5` | Endpoint upload question |
| 65 | 2026-01-24 02:12:58 | REMOVED | `1fabf86` | Fix deep link 404 |
| 66 | 2026-01-24 01:47:51 | REMOVED | `33b4298` | Fix hosting frontend |
| 67 | 2026-01-23 20:25:15 | REMOVED | `a02e663` | Update patch |
| 68 | 2026-01-23 18:50:51 | REMOVED | `3e33ae3` | Update CORS origins to allow only production frontend URLs |
| 69 | 2026-01-23 18:40:16 | REMOVED | `3e33ae3` | Update CORS origins to allow only production frontend URLs |
| 70 | 2026-01-23 04:49:24 | REMOVED | `d42226a` | Comment out code in populateDB scripts & update GOOGLE_CLIENT_ID |
| 71 | 2026-01-23 00:53:53 | REMOVED | `d42226a` | Comment out code in populateDB scripts & update GOOGLE_CLIENT_ID |
| 72 | 2026-01-22 04:01:51 | REMOVED | `e0960be` | Update README |
| 73 | 2026-01-21 23:07:30 | REMOVED | `2f17a94` | Updated the build command in frontend |
| 74 | 2026-01-20 22:03:24 | REMOVED | `2f92eca` | Fix leaderboards |

---
**Total:** 74 deployments (1 active SUCCESS, 73 removed)

Based on the comprehensive log search, here is the complete list of ALL relevant schema changes made to `Postgres-bLlU`:

### Hosted DB Schema Changes Log

| Date & Time | Operation | Table | Details |
| :--- | :--- | :--- | :--- |
| 2026-02-18 22:04:09 | `ALTER TABLE` | `submission` | Modified (details not fully logged) |
| 2026-02-18 22:05:05 | `ALTER TABLE` | `submission` | Modified (details not fully logged) |
| 2026-02-21 02:49:36 | `CREATE TABLE` | `most_recent_submission` | New table created |
| 2026-03-08 19:46:09 | `ALTER TABLE` | `question_instance` | `DROP COLUMN is_riddle_complete` |
| 2026-03-08 19:46:33 | `ALTER TABLE` | `question_instance` | `DROP COLUMN is_riddle_complete` (retry) |
| 2026-03-11 16:09:56 | `ALTER TABLE` | `test_case` | `ALTER COLUMN expected_output TYPE JSONB USING expected_output::jsonb` |
| 2026-03-11 16:11:27 | `ALTER TABLE` | `most_recent_submission`| `DROP CONSTRAINT uix_most_recent_submission` |
| 2026-04-3  05:47:84| `CREATE TABLE` | `long_term_statistics` | Created (not in deployment logs, first used 2026-04-13, but errors show column mismatch) |

## Some Railways metrics

<img width="1544" height="740" alt="image" src="https://github.com/user-attachments/assets/35f0ca20-cb99-44da-a258-5e9988d1dae4" />
<img width="1500" height="605" alt="image" src="https://github.com/user-attachments/assets/9eed3bcb-c886-4f79-b288-c362c854243f" />
<img width="1519" height="629" alt="image" src="https://github.com/user-attachments/assets/a2e2aac9-b2a0-4120-893c-b2fd20491011" />

# Supabase Usage Analysis

## Plan Overview
- **Plan:** Free Plan  
- **Billing Period:** 28 Mar 2026 – 28 Apr 2026  
- **Projects:** 1 (j-ackamir's Project)

---

## Storage Usage

- **Storage Size:** 0.064 GB (~64 MB)
- **Database Size:** 0.027 GB (~27 MB)

### Analysis
- Usage is **very low** relative to free tier limits.
- Database is lightweight → likely early-stage or MVP.
- Storage includes files (images, uploads, etc.) but still minimal.

---

## Network Usage

### Egress (Outbound Data)
- **Total Egress:** 0.003 GB (~3 MB)
- **Cached Egress:** 0.013 GB (~13 MB)

### Daily Activity Insights
- Peak usage observed on **April 2**:
  - Storage Egress: ~3.027 MB
  - Cached Egress: ~12.374 MB

- Other days:
  - Minimal traffic (~66 KB – 132 KB)

### Analysis
- Traffic is **extremely low and sporadic**
- Likely usage:
  - Testing
  - Small API calls
  - Limited frontend interaction

- Cached egress > direct egress:
  - Indicates **good caching efficiency**
  - Most requests are served from cache (CDN benefit)

---

## Storage Trends

- **Average Storage per Day:** ~65.679 MB
- Storage remains **stable across days**

### Analysis
- No significant data growth
- No heavy uploads or scaling yet
- Consistent footprint → predictable usage

---

## Limits & Risk

- Free plan includes:
  - ~500 MB database limit
  - Limited bandwidth

### Current Status
- You are using:
  - ~5% of DB limit
  - ~13% of storage (approx)
**No immediate risk of hitting limits**

---

## Overall Assessment

### Strengths
- Very low resource usage → cost efficient
- Stable storage footprint
- Good caching behavior
- No scaling bottlenecks yet

### Weaknesses
- Low traffic → product likely not in active use
- No stress on system → performance untested at scale

---

## Recommendations

### 1. Prepare for Growth
- Add monitoring (queries/sec, latency)
- Track API usage patterns

### 2. Optimize Early
- Structure DB indexes now (before scaling)
- Normalize or denormalize depending on use case

### 3. Simulate Load
- Test with:
  - Concurrent users
  - Bulk reads/writes

### 4. Plan Upgrade Trigger
Upgrade from Free Plan when:
- DB size > 300–400 MB
- Egress spikes (real users onboarded)
- Need for reliability / SLA

---

## Key Takeaway

> Our Supabase usage reflects an **early-stage / development environment** with minimal load, stable storage, and efficient caching ideal for iteration but not yet production-scale.

# Deployment History (Netlify)

| Deploy ID | Date | Status | Branch |
|-----------|------|--------|--------|
| 69dc2fcf9d2b3d0008bd156c | 04/12/2026 19:50:39 | ready | main |
| 69da9edcb2dfa60008ceeca6 | 04/11/2026 15:19:56 | ready | main |
| 69da961a5c4c1200085a0d3a | 04/11/2026 14:42:34 | ready | main |
| 69d9aa678b688c00087bcdbb | 04/10/2026 21:56:55 | error | main |
| 69d964fa209bee00080a2ac4 | 04/10/2026 17:00:42 | ready | main |
| 69d19999f768f500083a6eb3 | 04/04/2026 19:07:05 | ready | main |
| 69ce01469451ad0008afd7c2 | 04/02/2026 01:40:22 | ready | main |
| 69cdfeeab6c36c00097667d1 | 04/02/2026 01:30:18 | ready | fix-google-sign-in-button-ui |
| 69cdfee8e267fc000896a09e | 04/02/2026 01:30:16 | ready | fix-google-sign-in-button-ui |
| 69cdfbf178803d0008bde510 | 04/02/2026 01:17:37 | ready | fix-google-sign-in-button-ui |
| 69cdfb08ab7bdd00080059d6 | 04/02/2026 01:13:44 | ready | fix-google-sign-in-button-ui |
| 69cdf688d8c98000084de241 | 04/02/2026 00:54:32 | ready | main |
| 69cdf415be69900008dc8f3b | 04/02/2026 00:44:05 | ready | fix-google-sign-in-button-ui |
| 69cdf413bbe9ca0008f2305a | 04/02/2026 00:44:03 | ready | fix-google-sign-in-button-ui |
| 69cdef409099e100088f96a2 | 04/02/2026 00:23:28 | ready | fix-google-sign-in-button-ui |
| 69cdef3debf1cd0008640f9d | 04/02/2026 00:23:25 | ready | fix-google-sign-in-button-ui |
| 69cdeb6fb6c36c000971baab | 04/02/2026 00:07:11 | ready | fix-google-sign-in-button-ui |
| 69cdeaf006e9230008cde145 | 04/02/2026 00:05:04 | ready | fix-google-sign-in-button-ui |
| 69cde99a14c184000853b2d6 | 04/01/2026 23:59:22 | ready | main |
| 69cde4529099e100088dab12 | 04/01/2026 23:36:50 | ready | 430-refresh-token-not-intercepted |
| 69cde44ffbc7e9000812dffa | 04/01/2026 23:36:47 | ready | 430-refresh-token-not-intercepted |
| 69cde26c342f960008a3d43d | 04/01/2026 23:28:44 | ready | 430-refresh-token-not-intercepted |
| 69cde26a9099e100088da1a4 | 04/01/2026 23:28:42 | ready | 430-refresh-token-not-intercepted |
| 69cde0a369d89500086be860 | 04/01/2026 23:21:07 | ready | 430-refresh-token-not-intercepted |
| 69cde0a11aa7730008f11379 | 04/01/2026 23:21:05 | ready | 430-refresh-token-not-intercepted |
| 69cddefdb6c36c00096d6059 | 04/01/2026 23:14:05 | ready | 430-refresh-token-not-intercepted |
| 69cddefb06e9230008cc9e94 | 04/01/2026 23:14:03 | ready | 430-refresh-token-not-intercepted |
| 69cddd2b503fe40008874c93 | 04/01/2026 23:06:19 | ready | 430-refresh-token-not-intercepted |
| 69cddcd114c184000851c809 | 04/01/2026 23:04:49 | ready | 430-refresh-token-not-intercepted |
| 69cdcfe30ae19900087b748f | 04/01/2026 22:09:39 | ready | 430-refresh-token-not-intercepted |
| 69cdc577c90ff80008774aee | 04/01/2026 21:25:11 | ready | main |
| 69cd8399edb6750008b817ca | 04/01/2026 16:44:09 | ready | fix-judge0-submission |
| 69cd8397b6c36c00095c3cfb | 04/01/2026 16:44:07 | ready | fix-judge0-submission |
| 69cd76f06d3a9700081b0a73 | 04/01/2026 15:50:08 | ready | fix-judge0-submission |
| 69cd76eded8290000829ad8d | 04/01/2026 15:50:05 | ready | fix-judge0-submission |
| 69cd6ceb78803d0008a2684a | 04/01/2026 15:07:23 | ready | main |
| 69cd6a9914c1840008ff424d | 04/01/2026 14:57:29 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd6a96a1acc900088029c1 | 04/01/2026 14:57:26 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd62c9c90ff8000860f574 | 04/01/2026 14:24:09 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd62c74dbed80008758c99 | 04/01/2026 14:24:07 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd62bf78da9f00084c50d9 | 04/01/2026 14:23:59 | ready | fix-judge0-submission |
| 69cd6023af100d00083e500b | 04/01/2026 14:12:51 | ready | fix-judge0-submission |
| 69cd5f2e503fe400086e838f | 04/01/2026 14:08:46 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd5f2ced82900008230a1d | 04/01/2026 14:08:44 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd5e5a9a34030008d59cf0 | 04/01/2026 14:05:14 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd5e5998caae0008ebd883 | 04/01/2026 14:05:13 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd5534c0dfd700091f0a48 | 04/01/2026 13:26:12 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd553152d5490008b69122 | 04/01/2026 13:26:09 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd4efdc5ed0400083dcc91 | 04/01/2026 12:59:41 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd47b7be29130008f7bedb | 04/01/2026 12:28:39 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd45d448514a00083b8362 | 04/01/2026 12:20:36 | ready | fix-judge0-submission |
| 69cd453c40fb6f000897645f | 04/01/2026 12:18:04 | ready | fix-judge0-submission |
| 69cd440cd8f0ae000894f070 | 04/01/2026 12:13:00 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cd3dce913b5b00095c37d6 | 04/01/2026 11:46:22 | ready | fix-judge0-submission |
| 69cc562c60ba2600086f5d4e | 03/31/2026 19:18:04 | ready | fix-judge0-submission |
| 69cc2b169320cf0008c9d293 | 03/31/2026 16:14:14 | error | Documentation-QuestionUpload |
| 69cc2b146073ce0008a839a1 | 03/31/2026 16:14:12 | error | Documentation-QuestionUpload |
| 69cc26fd24657200087d08d9 | 03/31/2026 15:56:45 | ready | Documentation-QuestionUpload |
| 69cc26fbeb3eba0008670758 | 03/31/2026 15:56:43 | ready | Documentation-QuestionUpload |
| 69cc19e48b26590008124c81 | 03/31/2026 15:00:52 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cc16c8f078470008285e8f | 03/31/2026 14:47:36 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cc1331ae6ef500083d90db | 03/31/2026 14:32:17 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cc1265fdbac50008a85be4 | 03/31/2026 14:28:53 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cc0e5140990d0009eeeeb7 | 03/31/2026 14:11:29 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cc02ebd694080008545919 | 03/31/2026 13:22:51 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cbfc7deaeffa0008184470 | 03/31/2026 12:55:25 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69cbf0cba5008e0008d5b103 | 03/31/2026 12:05:31 | ready | feat/425-fix-skeleton-ui-enhancements |
| 69caeff2e0f9cf000897a6e8 | 03/30/2026 17:49:38 | ready | fix-leaderboard |
| 69cac6f10e0dc70008ec2e62 | 03/30/2026 14:54:41 | ready | Documentation-QuestionUpload |
| 69cac6ef9e66d50008d32a35 | 03/30/2026 14:54:39 | ready | Documentation-QuestionUpload |
| 69cac3cad48a8e000876cc0c | 03/30/2026 14:41:14 | ready | Documentation-QuestionUpload |
| 69cac3c75d470e0008d31a2d | 03/30/2026 14:41:11 | ready | Documentation-QuestionUpload |
| 69cac32245be5000074373ac | 03/30/2026 14:38:26 | ready | Documentation-QuestionUpload |
| 69cac31ffacb180008701190 | 03/30/2026 14:38:23 | ready | Documentation-QuestionUpload |
| 69cac0d7726eac0008eb6fa1 | 03/30/2026 14:28:39 | ready | Documentation-QuestionUpload |
| 69cac0d46b32f900086c7d1f | 03/30/2026 14:28:36 | ready | Documentation-QuestionUpload |
| 69ca942223cd3e0008a5091c | 03/30/2026 11:17:54 | ready | main |
| 69c9fe88429d090008714c2c | 03/30/2026 00:39:36 | ready | fix/423-fix-managequestions-skeleton |
| 69c9fe8661291400084bd958 | 03/30/2026 00:39:34 | ready | fix/423-fix-managequestions-skeleton |
| 69c9fca31a9e6f0008c6ef12 | 03/30/2026 00:31:31 | ready | main |
| 69c9f9f658ac790008da277e | 03/30/2026 00:20:06 | ready | fix/423-fix-managequestions-skeleton |
| 69c9f98835f4a00008fcf5c1 | 03/30/2026 00:18:16 | ready | fix/423-fix-managequestions-skeleton |
| 69c9f83593e9bb00081b2bf0 | 03/30/2026 00:12:37 | ready | cristina/quick-fix |
| 69c9f83336e3b30008987756 | 03/30/2026 00:12:35 | ready | cristina/quick-fix |
| 69c9f4791674860008253888 | 03/29/2026 23:56:41 | ready | cristina/quick-fix |
| 69c9f477f8b5c100081be262 | 03/29/2026 23:56:39 | ready | cristina/quick-fix |
| 69c9eb451edbb100082b26e3 | 03/29/2026 23:17:25 | ready | cristina/quick-fix |
| 69c9eb42a44afe0008d0023a | 03/29/2026 23:17:22 | ready | cristina/quick-fix |
| 69c9e6ba723cc50008032455 | 03/29/2026 22:58:02 | ready | hosting |
| 69c9df7ebeb0360008d590b5 | 03/29/2026 22:27:10 | ready | main |
| 69c9cd7261291400076d127f | 03/29/2026 21:10:10 | error | main |
| 69c9c81721735500089cf942 | 03/29/2026 20:47:19 | ready | main |
| 69c9be441a9e6f0008d3c81d | 03/29/2026 20:05:24 | ready | main |
| 69c9a4d1f8b5c1000812dffc | 03/29/2026 18:16:49 | ready | main |
| 69c94d64429d0900085beac5 | 03/29/2026 12:03:48 | ready | main |
| 69c8044516748600086d2e22 | 03/28/2026 12:39:33 | ready | main |
| 69c7e5558f65c6000874a33d | 03/28/2026 10:27:33 | error | main |
| 69c6efbee1ace20008797249 | 03/27/2026 16:59:42 | ready | main |
| 69c68ea0a881dc0009f48067 | 03/27/2026 10:05:20 | ready | main |
| 69c5bdf446a63f00082e0139 | 03/26/2026 19:15:00 | ready | main |
 
---


**Total:** 100 deployments 


### Key Issues Found

* **2026-04-13:** Multiple errors attempting to `INSERT` into `long_term_statistics` with columns `question_id`, `event_id`, and `riddle_id` — but the table doesn't have a `question_id` column (Error: *"column 'question_id' of relation 'long_term_statistics' does not exist"*).
* **Impact:** This indicates the `long_term_statistics` table was created with different columns than what the application is currently trying to use.
# Deployment Plan

To read about the Deployment Plan, refer to: [Deployment Plan and User Feedback](https://github.com/cristina-trofimov/thinkly/wiki/Deployment-Plan-and-User-Feedback)