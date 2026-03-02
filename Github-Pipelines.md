# Continuous Integration Pipelines

This repository uses **GitHub Actions** to automatically run tests, perform static code analysis, and upload coverage reports for both the **frontend (React)** and **backend (Python)** applications.

There are **two main workflows**:

1. **[CI Pipeline](https://github.com/cristina-trofimov/thinkly/blob/YeeHawCordinator2-patch-1/.github/workflows/CI_Pipeline.yml)** – Runs automated tests for both the frontend and backend on every push or pull request.
2. **[Code Analysis Pipeline](https://github.com/cristina-trofimov/thinkly/blob/main/.github/workflows/sonarqube.yml)** – Runs static analysis, test coverage, and code quality reporting via **SonarQube** and **Codecov**.

---

## CI Pipeline

**File:** `.github/workflows/CI_Pipeline.yml`

### **Overview**
This workflow ensures that all commits and pull requests are validated through testing before being merged. It covers:
- Python backend tests (via `pytest`)
- React frontend unit tests (via `npm test`)
- End-to-end (E2E) tests (via `Cypress`)
- Frontend linting (via `ESLint`)
- Backend linting (via `Ruff`)

### **Trigger**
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

#### Backend Tests — python-tests
**Environment:** ubuntu-latest
**Language:** Python 3.11

**Steps:**
- Check out the code
- Set up Python
- Install dependencies from backend/src/requirements.txt
- Run tests with pytest

**Environment Variables:**
- `PYTHONPATH`: Set to `.` for proper module resolution
- `BREVO_API_KEY`: Test API key for email service
- `DEFAULT_SENDER_EMAIL`: Test sender email

**Key snippet:**
```yaml
run: pytest --maxfail=1 --disable-warnings -q
```
This stops after the first test failure for faster feedback.

#### Frontend Tests — react-tests
**Environment:** ubuntu-latest
**Language:** Node.js (v20.19.0)

**Steps:**
- Check out the code
- Install dependencies using npm ci (faster and reproducible)
- Run unit tests with npm test

**Command used:**
```yaml
npm test -- --watchAll=false
```

#### End-to-End Tests — e2e-tests
**Tools:** Cypress
**Purpose:** Ensures the frontend app works correctly in a browser environment.

**Steps:**
- Install dependencies
- Install Cypress
- Start the development server and run tests using start-server-and-test

**Key snippet:**
```yaml
run: npx start-server-and-test "npm run dev" http://localhost:5173 "npm run cypress:run -- --headless --browser chrome"
```
This spins up the frontend, waits for it to be ready, and then executes Cypress tests in headless Chrome mode.

#### Frontend Linting — lint-frontend
**Environment:** ubuntu-latest  
**Language:** Node.js (v20.19.0)  
**Tool:** ESLint

**Steps:**
- Check out the code
- Set up Node.js
- Install dependencies with npm ci
- Run linting checks

**Command used:**
```yaml
npm run lint
```
Validates code style and catches potential errors in the React frontend.

#### Backend Linting — lint-backend
**Environment:** ubuntu-latest  
**Language:** Python 3.11  
**Tool:** Ruff

**Steps:**
- Check out the code
- Set up Python
- Install Ruff (fast Python linter)
- Run linting checks on the source code

**Command used:**
```yaml
ruff check src/
```
Ruff is an extremely fast Python linter written in Rust that checks for code quality issues and style violations in the backend code.

---

## Code Analysis Pipeline

**File:** `.github/workflows/sonarqube.yml`

### Overview
This workflow performs code quality analysis and test coverage reporting using:
- SonarQube
- Codecov

It helps maintain code quality, coverage visibility, and consistency across frontend and backend.

### Trigger
```yaml
on:
  push:
    branches:
      - '**'
  pull_request:
```
Runs on every branch push and on pull requests.

### Steps

#### 1. Checkout
Ensures a full clone (fetch-depth: 0) for accurate analysis history.

#### 2. Frontend Setup
- Installs Node.js dependencies
- Runs Jest tests with coverage output (lcov.info)
```yaml
run: npm test -- --coverage
```

#### 3. Backend Setup
- Creates a virtual environment
- Installs dependencies from requirements.txt
- Runs pytest with coverage reporting to coverage.xml
```yaml
pytest --cov=src --cov-branch --cov-report=xml:coverage.xml
```

#### 4. SonarQube Scan
Uses the official SonarSource GitHub Action to analyze both frontend and backend.

**Key configuration:**
```yaml
-Dsonar.sources=./frontend/src,./backend/src
-Dsonar.tests=./frontend/tests,./backend/tests
-Dsonar.javascript.lcov.reportPaths=./frontend/coverage/lcov.info
-Dsonar.python.coverage.reportPaths=./backend/coverage.xml
```

SonarQube uses these reports to measure:
- Code coverage
- Code smells
- Bugs and vulnerabilities
- Maintainability metrics

**Requires:**
```yaml
SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

#### 5. Upload Coverage to Codecov
Uploads coverage results from both frontend and backend to Codecov for unified visibility.
```yaml
files: ./frontend/coverage/lcov.info,./backend/coverage.xml
```

**Requires:**
```yaml
CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
```

### Summary
| Step | Tool | Purpose |
|------|------|---------|
| Node setup | npm / Jest | Run frontend tests with coverage |
| Python setup | pytest | Run backend tests with coverage |
| SonarQube | SonarSource | Analyze code quality |
| Codecov | codecov-action | Upload coverage results |

---

## Secrets Used
| Secret | Description |
|--------|-------------|
| SONAR_TOKEN | Authentication token for SonarQube server |
| CODECOV_TOKEN | Token for uploading coverage reports to Codecov |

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
