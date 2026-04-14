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
# Deployment History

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

---

### Key Issues Found

* **2026-04-13:** Multiple errors attempting to `INSERT` into `long_term_statistics` with columns `question_id`, `event_id`, and `riddle_id` — but the table doesn't have a `question_id` column (Error: *"column 'question_id' of relation 'long_term_statistics' does not exist"*).
* **Impact:** This indicates the `long_term_statistics` table was created with different columns than what the application is currently trying to use.
# Deployment Plan

To read about the Deployment Plan, refer to: [Deployment Plan and User Feedback](https://github.com/cristina-trofimov/thinkly/wiki/Deployment-Plan-and-User-Feedback)