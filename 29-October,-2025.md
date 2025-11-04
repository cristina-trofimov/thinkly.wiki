 # Comments from stakeholder:

## UI/UX
•	Breadcrumbs: Remove global “Home › …” breadcrumbs. Use breadcrumbs only where there’s real hierarchy (e.g., Algo Time › Question X, Dashboard › Manage Accounts).
•	Hover states: Non-buttons should not look interactive.(e.g in homepage banner is actually a clickable button)
## Roles & Permission :
•	Admin dashboard visibility: Only visible to Admin/Owner.
•	Account deletion: Keep accounts by default (for longitudinal stats). Include deletion as a rare admin tool.
•	Role model: Owner (1) > Admin > User. Only Owner can grant/revoke Admin.
## Analytics:
•	New accounts over last 24h (sparkline + number).
•	Participation over time (overall & by competition).
•	Questions solved count (hour, 24h, 7d).
•	Avg time-to-solve by difficulty (trend).
•	Number of logins (daily).
## Competition:
Competition flow (backend/logic)
•	States: SCHEDULED → LIVE → ENDED.
### •	Join rules:
•	SCHEDULED: Users can Join (pre-join).
•	LIVE: Users can Join now (enter late).
•	ENDED: Join disabled.
•	Roster: Users appear in roster on join (not only on first submit). Handle “joined but never submitted” as valid participant with 0 submissions.
•	Concurrency target: handle 100 concurrent users (baseline requirement surfaced).
