> Discuss how you will test your system. Discuss continuous integration strategy.
> Discuss how code/pull-requests will be reviewed and approved.
> You will use GitHub actions.

### Testing Strategy:

Backend Unit Testing: Using Pytest to test API endpoints, database operations, and business logic. <br/>
Frontend Unit Testing: Using Jest to test React components, utility functions, and UI behavior.<br/>
Integration Testing: Using Cypress to test end-to-end flows, including login, problem submission, and leaderboard updates.<br/>
Code Quality & Coverage: Using SonarQube for static code analysis and Codecov to track test coverage metrics.<br/>
Linting: Added ESLINT for frontend and RUFF for the backend in the testing pipeline to ensure quality commits and better naming conventions

### Continuous Integration (CI):

CI Pipeline: Implemented via GitHub Actions. The pipeline runs on all pushes and pull requests for every branch.<br/>
Checks: All tests (backend, frontend, integration, linting) and SonarQube checks must pass before a PR can be merged.<br/>
Pull Request Workflow: At least one team member must review each pull request. If changes are requested, the PR must be re-approved after updates before it can be merged.<br/>

### Goals:

Ensure that new code does not break existing functionality.<br/>
Maintain high code quality and consistent coverage.<br/>
Catch bugs early in the development cycle.<br/>