> List your naming conventions or just provide a link to the standard ones used online.
> For example: [Java naming conventions](http://www.oracle.com/technetwork/java/codeconventions-135099.html)


These are the naming conventions we agreed on as a team. They're widely used across the industry and align well with the technologies we're using for development. Following these conventions will help us keep our codebase clean, consistent, and easy to collaborate on as we build features.

---

## Backend (Python/FastAPI)

### Files and Folders
- Use **snake_case** for everything
- Example: `session_service.py`, `leaderboard_manager.py`...

### Functions and Variables
- **snake_case** for functions and variables
- Be explicit with names
```python
def calculate_session_score(submission_id: int, session_id: str) -> int:
    total_points = 0
    # ...
```

### Classes
- **PascalCase** for class names
```python
class LeaderboardService:
    pass

class AlgoTimeSession:
    pass
```

### Constants
- **UPPER_SNAKE_CASE** for constants
```python
MAX_SUBMISSION_SIZE = 1024 * 1024
PROBLEMS_PER_SESSION = 6
SUPPORTED_LANGUAGES = ["python", "java", "cpp", "javascript"]
```

---

## Frontend (React/TypeScript)

### Files and Folders
- **kebab-case** for folders: `components/`, `session-management/`...
- **PascalCase** for component files: `SessionLeaderboard.tsx`,  `RiddleLock.tsx`...
- **camelCase** for utility files: `sessionApi.ts`, `timeFormatters.ts`...


### Components
- **PascalCase** for component names
```typescript
export function SessionLeaderboard() {
  // Real-time leaderboard during active competition
}

export function ProblemList() {
  // Displays the 6 problems for current session
}

```

### Variables and Functions
- **camelCase** for variables, functions, and hooks
```typescript
const sessionScore = calculateScore(submissions);
const [isSessionActive, setIsSessionActive] = useState(false);

function handleJoinSession(sessionUrl: string) {
  // Join AlgoTime session via unique URL
}

function unlockProblem(riddleAnswer: string) {
  // Unlock problem after solving riddle
}
```

### Types and Interfaces
- **PascalCase** with descriptive names
```typescript
interface ProblemSubmission {
  id: number;
  code: string;
  language: 'python' | 'java' | 'cpp' | 'javascript';
  runtime: number;
  memoryUsage: number;
}

```

### Constants
- **UPPER_SNAKE_CASE** for true constants
- **camelCase** for config objects
```typescript
const MAX_CODE_LENGTH = 10000;
const PROBLEMS_PER_SESSION = 6;

const editorConfig = {
  theme: 'vs-dark',
  fontSize: 14,
  supportedLanguages: ['python', 'java', 'cpp', 'javascript'],
};
```

---

## Database (PostgreSQL)

- **snake_case** for table names, column names, and constraints
- Use plural names for tables: `users`, `algotime_sessions`, `problem_submissions`, `leaderboards`...
- Be explicit with foreign keys: `user_id`, `session_id`, `problem_id`
```sql
CREATE TABLE algotime_sessions (
    session_id VARCHAR(255) PRIMARY KEY,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    is_active BOOLEAN DEFAULT TRUE
);

```

---

## API Endpoints (REST)

- Use **kebab-case** for URLs
```
# Session Management
POST   /api/algotime-sessions             
GET    /api/algotime-sessions/{sessionId}
GET    /api/algotime-sessions/{sessionId}/problems
POST   /api/algotime-sessions/{sessionId}/join

```

---


## Git Branches

- **kebab-case** with a prefix indicating type and issue number
- Format: `<type>/<issue-number>-<description>`
```
feature/23-session-management
bugfix/12-submission-timeout
hotfix/34-leaderboard-calculation
```


- For commit messages: short, imperative style (e.g. Add new booking route, Fix null userId bug)
