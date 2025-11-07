# Continuous Integration Pipelines

This repository uses **GitHub Actions** to automatically run tests, perform static code analysis, and upload coverage reports for both the **frontend (React)** and **backend (Python)** applications.

There are **two main workflows**:

1. **[CI Pipeline](https://github.com/cristina-trofimov/thinkly/blob/YeeHawCordinator2-patch-1/.github/workflows/CI_Pipeline.yml)** – Runs automated tests for both the frontend and backend on every push or pull request.
2. **[Code Analysis Pipeline](https://github.com/cristina-trofimov/thinkly/blob/main/.github/workflows/sonarqube.yml)** – Runs static analysis, test coverage, and code quality reporting via **SonarQube** and **Codecov**.

---

## CI Pipeline

**File:** `.github/workflows/ci.yml`

### **Overview**
This workflow ensures that all commits and pull requests are validated through testing before being merged. It covers:
- Python backend tests (via `pytest`)
- React frontend unit tests (via `npm test`)
- End-to-end (E2E) tests (via `Cypress`)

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

---

