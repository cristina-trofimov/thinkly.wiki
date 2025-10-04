> Discuss how you will test your system. Discuss continuous integration strategy.
> Discuss how code/pull-requests will be reviewed and approved
> You will use GitHub actions.

### Testing Strategy:

Backend Unit Testing: Using Pytest to test API endpoints, database operations, and business logic.
Frontend Unit Testing: Using Jest to test React components, utility functions, and UI behavior.
Integration Testing: Using Cypress to test end-to-end flows, including login, problem submission, and leaderboard updates.
Code Quality & Coverage: Using SonarQube for static code analysis and Codecov to track test coverage metrics.

### Continuous Integration (CI):

CI Pipeline: Implemented via GitHub Actions. The pipeline runs on all pushes and pull requests for every branch.
Checks: All tests (backend, frontend, integration) and SonarQube checks must pass before a PR can be merged.
Pull Request Workflow: At least one team member must review each pull request. If changes are requested, the PR must be re-approved after updates before it can be merged.

### Goals:

Ensure that new code does not break existing functionality.
Maintain high code quality and consistent coverage.
Catch bugs early in the development cycle.