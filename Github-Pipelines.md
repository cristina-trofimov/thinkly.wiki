# Continuous Integration Pipelines

This repository uses **GitHub Actions** to automatically run tests, perform static code analysis, and upload coverage reports for both the **frontend (React)** and **backend (Python)** applications.

There are **two main workflows**:

1. **[CI Pipeline](https://github.com/cristina-trofimov/thinkly/blob/main/.github/workflows/CI_Pipeline.yml)** – Runs automated tests, linting, and E2E checks on every push or pull request.
2. **[Code Analysis Pipeline](https://github.com/cristina-trofimov/thinkly/blob/main/.github/workflows/sonarqube.yml)** – Runs static analysis, test coverage, and code quality reporting via **SonarQube** and **Codecov**.

---

## CI Pipeline

**File:** `.github/workflows/CI_Pipeline.yml`

### Overview
This workflow ensures that all commits and pull requests are validated through testing before being merged. It covers:
- Python backend tests (via `pytest`)
- React frontend unit tests (via `npm test`)
- End-to-end (E2E) tests (via `Cypress`)
- Frontend linting (via `ESLint`)
- Backend linting (via `Ruff`)

### Trigger
```yaml
on:
  push:
    branches:
      - '**'
  pull_request:
    branches:
      - '**'
```
The workflow runs on all branches for both push and pull request events.

### Jobs Breakdown

#### Backend Tests — `python-tests`
**Environment:** ubuntu-latest  
**Language:** Python 3.11

**Steps:**
- Check out the code
- Set up Python
- Cache pip dependencies (keyed on `backend/requirements.txt`)
- Install dependencies from `backend/requirements.txt`
- Run tests with `pytest`

**Environment Variables:**
| Variable | Value |
|----------|-------|
| `PYTHONPATH` | `.` |
| `BREVO_API_KEY` | test-brevo-key |
| `SUPABASE_URL` | placeholder Supabase URL |
| `SUPABASE_ANON_KEY` | placeholder JWT |
| `DEFAULT_SENDER_EMAIL` | test@example.com |
| `DATABASE_URL` | `sqlite+pysqlite:///:memory:` |
| `JUDGE0_URL` | Judge0 instance URL |

**Command used:**
```yaml
pytest --maxfail=1 --disable-warnings -q
```
Stops after the first test failure for faster feedback.

---

#### Frontend Tests — `react-tests`
**Environment:** ubuntu-latest  
**Language:** Node.js v20.19.0

**Steps:**
- Check out the code
- Set up Node.js
- Cache npm dependencies (keyed on `frontend/package-lock.json`)
- Install dependencies with `npm ci`
- Run unit tests

**Command used:**
```yaml
npm test -- --watchAll=false
```

---

#### End-to-End Tests — `e2e-tests`
**Tool:** Cypress  
**Environment:** ubuntu-latest  
**Language:** Node.js v20.19.0

**Runs on:** `main`, `dev` branches and all pull requests (skipped on other branch pushes to avoid flaky failures).

**Steps:**
- Check out the code
- Set up Node.js
- Cache npm dependencies
- Install dependencies with `npm ci`
- Start the dev server and run Cypress in headless Chrome

**Command used:**
```yaml
uses: cypress-io/github-action@v6
with:
  start: npm run dev
  wait-on: 'http://localhost:5173'
  wait-on-timeout: 60
  browser: chrome
  headed: false
```

**Environment Variables:**
| Variable | Value |
|----------|-------|
| `VITE_SUPABASE_URL` | placeholder Supabase URL |
| `VITE_SUPABASE_ANON_KEY` | placeholder key |
| `VITE_BACKEND_URL` | `http://localhost:8080` |

---

#### Frontend Linting — `lint-frontend`
**Environment:** ubuntu-latest  
**Language:** Node.js v20.19.0  
**Tool:** ESLint

**Steps:**
- Check out the code
- Set up Node.js
- Cache npm dependencies
- Install dependencies with `npm ci`
- Run linting checks

**Command used:**
```yaml
npm run lint
```

---

#### Backend Linting — `lint-backend`
**Environment:** ubuntu-latest  
**Language:** Python 3.11  
**Tool:** Ruff

**Steps:**
- Check out the code
- Set up Python
- Install Ruff
- Run linting on the source directory

**Command used:**
```yaml
ruff check src/
```
Ruff is a fast Python linter written in Rust that checks for code quality issues and style violations.

---

## Code Analysis Pipeline

**File:** `.github/workflows/sonarqube.yml`

### Overview
This workflow performs code quality analysis and test coverage reporting using **SonarQube** and **Codecov**. It runs as a single job, sequentially setting up both frontend and backend environments.

### Trigger
```yaml
on:
  push:
    branches:
      - '**'
  pull_request:
    types: [opened, synchronize, reopened]
```

### Steps

#### 1. Checkout
Full clone (`fetch-depth: 0`) for accurate analysis history.

#### 2. Frontend Setup & Tests
- Sets up Node.js v20.19.0
- Installs dependencies with `npm ci`
- Runs Jest with coverage output in `lcov` format

**Command used:**
```yaml
npm test -- --coverage --watchAll=false --coverageReporters=lcov
```

#### 3. Backend Setup & Tests
- Installs system dependencies for `lxml` (`libxml2-dev`, `libxslt-dev`)
- Sets up Python 3.11
- Creates a virtualenv and installs dependencies from `requirements.txt` plus `pytest-cov`
- Runs pytest with branch coverage, outputting `coverage.xml`

**Command used:**
```yaml
pytest --cov=src --cov-branch --cov-report=xml:coverage.xml --cov-report=term --disable-warnings -q
```

#### 4. Coverage Verification
Two shell steps verify that the expected coverage files were actually generated before proceeding:
- `frontend/coverage/lcov.info`
- `backend/coverage.xml`

If either file is missing the step fails with a descriptive error.

#### 5. Coverage Path Fix for SonarQube
A `sed` step patches `backend/coverage.xml` so file paths are relative to the project root (`backend/src/...`) and the `<sources>` tag is removed — required for SonarQube to correctly map coverage to source files.

#### 6. SonarQube Scan
Uses the official `SonarSource/sonarqube-scan-action@v6` to analyze both frontend and backend.

**Key configuration:**
```yaml
-Dsonar.sources=frontend/src,backend/src
-Dsonar.tests=frontend/tests,backend/tests
-Dsonar.exclusions=**/node_modules/**,**/dist/**,**/database_operations/**,**/init_db.py,**/__init__.py,**/*.config.ts,**/config.ts,**/db.py,**/hooks/**,**/shadcn-io/**,**/models/**,**/logging_config.py,**/ui/**,src/types/**/*.ts,**/*.type.ts,**/*.types.ts,frontend/src/lib/axiosClient.tsx
-Dsonar.javascript.lcov.reportPaths=frontend/coverage/lcov.info
-Dsonar.python.coverage.reportPaths=backend/coverage.xml
-Dsonar.python.version=3.11
```

SonarQube uses these reports to measure code coverage, code smells, bugs, vulnerabilities, and maintainability metrics.

#### 7. Severity Gate
After the scan, a `curl` call queries the SonarQube API and fails the pipeline if thresholds are exceeded:
- Any **BLOCKER** issues → fail
- More than **3 CRITICAL** issues → fail

#### 8. Upload Coverage to Codecov
Uploads coverage results from frontend and backend separately, each with their own flag.

| Upload | File | Flag |
|--------|------|------|
| Frontend | `frontend/coverage/lcov.info` | `frontend` |
| Backend | `backend/coverage.xml` | `backend` |

---

## Secrets Used
| Secret | Description |
|--------|-------------|
| `SONAR_TOKEN` | Authentication token for SonarQube server |
| `SONAR_HOST_URL` | URL of the SonarQube server instance |
| `CODECOV_TOKEN` | Token for uploading coverage reports to Codecov |

---

## Benefits
- Automated quality control on every commit
- Unified test coverage for frontend and backend
- Early detection of bugs and regressions
- Metrics on code health and maintainability
- Confidence in merges and releases

---

## Viewing Pipeline Results

[**GitHub Actions**](https://github.com/cristina-trofimov/thinkly/actions)

[**SonarQube Dashboard**](https://sonarcloud.io/project/overview?id=cristina-trofimov_thinkly)

[**Codecov Dashboard**](https://app.codecov.io/gh/cristina-trofimov/thinkly)