# Technology Stack & Tools

---

## Cloud Services & Deployment

### Railway.app
**Purpose**: Cloud platform for backend API and Judge0 deployment.  
Railway provides seamless deployment with automatic scaling, built-in PostgreSQL databases, and environment variable management, making it ideal for hosting our FastAPI backend and Judge0 code execution engine with minimal DevOps overhead.

### Vercel
**Purpose**: Static site hosting and frontend deployment.  
Vercel offers edge network distribution, automatic HTTPS, and instant deployments for our React frontend, ensuring fast global performance with built-in CI/CD integration that deploys every Git push automatically.

---

## Database

### PostgreSQL
**Purpose**: Primary relational database for persistent data storage.  
PostgreSQL handles all application data including user accounts, competition records, scoreboards, problem sets, and submission history with ACID compliance, ensuring data integrity and supporting complex queries for leaderboard aggregations and analytics.

---

## Backend Framework & Tools

### FastAPI
**Purpose**: Modern Python web framework for building REST APIs.  
FastAPI provides automatic API documentation (Swagger/OpenAPI), async/await support for high performance, built-in data validation with Pydantic, and type hints for better code maintainability, making it perfect for our high-throughput competition platform.

### SQLAlchemy
**Purpose**: Python SQL toolkit and Object-Relational Mapping (ORM) library.  
SQLAlchemy abstracts database operations into Python objects, providing a clean interface for complex queries, relationship management, and database migrations through Alembic, while preventing SQL injection attacks through parameterized queries.

### Judge0
**Purpose**: Open-source code execution engine for running and evaluating submissions.  
Judge0 safely executes user-submitted code in isolated Docker containers with 60+ language support, time/memory limits, and standardized testing, ensuring secure sandboxed execution that prevents malicious code from affecting the server.

### bcrypt
**Purpose**: Password hashing library for secure authentication.  
bcrypt uses adaptive hashing with salts to protect user passwords, making brute-force attacks computationally infeasible even if the database is compromised, and its adjustable work factor ensures security can scale with hardware advances.

### PyJWT & python-jose
**Purpose**: JSON Web Token (JWT) implementation for stateless authentication.  
These libraries enable secure token-based authentication where users receive signed tokens after login, eliminating the need for server-side sessions and allowing horizontal scaling while maintaining security through cryptographic signatures.

### Google Auth Libraries
**Purpose**: Google OAuth 2.0 integration for third-party authentication.  
`google-auth`, `google-auth-oauthlib`, and `google-auth-httplib2` enable "Sign in with Google" functionality, allowing users to authenticate without creating separate passwords while we verify tokens directly with Google's servers for maximum security.

### Brevo 
**Purpose**: Transactional email service for user notifications.  
Brevo provides reliable email delivery with templates, tracking, and analytics for sending password resets, competition reminders, result notifications, and account verification emails with high deliverability rates and built-in spam protection.

### Pydantic
**Purpose**: Data validation and settings management using Python type annotations.  
Pydantic validates all incoming API request data against defined schemas, automatically converting types and providing clear error messages for invalid data, ensuring our API only processes well-formed requests and preventing many common bugs.

### Alembic
**Purpose**: Database migration tool for SQLAlchemy.  
Alembic manages database schema changes over time with version-controlled migration scripts, allowing us to safely update database structures in development and production while maintaining data integrity and providing rollback capabilities.

### httpx & requests
**Purpose**: HTTP client libraries for external API calls.  
These libraries handle communication with external services like Judge0, Google OAuth, and Brevo email API, with `httpx` providing async support for non-blocking I/O operations and `requests` offering a simpler synchronous interface.

### Python-dotenv
**Purpose**: Environment variable management for configuration.  
Python-dotenv loads configuration from `.env` files into environment variables, keeping sensitive data like API keys, database credentials, and JWT secrets out of source code and enabling different configurations for development, testing, and production.

### NumPy & Pandas
**Purpose**: Data manipulation and numerical computing libraries.  
NumPy provides efficient array operations for scoring calculations, while Pandas offers powerful data structures (DataFrames) for analyzing competition results, generating reports, and processing bulk user data with SQL-like operations.

### Matplotlib & Seaborn
**Purpose**: Data visualization libraries for analytics and reporting.  
These libraries generate charts and graphs for competition statistics, performance trends, and user progress visualization, with Matplotlib providing low-level plotting control and Seaborn offering high-level statistical visualizations.

### BeautifulSoup4, Selenium & lxml
**Purpose**: Web scraping and parsing libraries (if needed).  
These tools enable automated data collection from external sources like problem repositories, scraping competition problems from other platforms for practice, or gathering educational content, with Selenium handling JavaScript-heavy sites.

### Pytest & pytest-cov
**Purpose**: Testing framework and coverage reporting for backend.  
Pytest provides a simple yet powerful testing framework with fixtures, parametrization, and plugins, while pytest-cov measures code coverage to ensure comprehensive test suites that catch bugs before deployment.

### Ruff
**Purpose**: Fast Python linter and code formatter.  
Ruff combines the functionality of multiple tools (Flake8, isort, Black) into one blazingly fast linter, enforcing PEP 8 style guidelines, detecting code smells, and auto-fixing issues to maintain consistent, high-quality Python code across the team.

---

## Frontend Framework & Tools

### React with TypeScript
**Purpose**: Component-based UI library with static type checking.  
React enables building interactive user interfaces with reusable components and efficient DOM updates through its virtual DOM, while TypeScript adds compile-time type safety that catches errors before runtime and improves IDE autocomplete and refactoring.

### Vite
**Purpose**: Next-generation frontend build tool and development server.  
Vite provides instant server start with hot module replacement (HMR), lightning-fast rebuilds during development, and optimized production bundles with code splitting, making the development experience significantly faster than traditional tools like Webpack.

### React Router DOM
**Purpose**: Declarative routing for React applications.  
React Router manages navigation between pages (login, dashboard, leaderboards, competitions) with client-side routing that doesn't require full page reloads, supporting nested routes, URL parameters, and programmatic navigation for a smooth single-page application experience.

### Shadcn/ui
**Purpose**: Accessible, customizable component library built on Radix UI.  
Shadcn provides beautifully designed, production-ready components (dialogs, dropdowns, tables, forms) that are accessible by default (ARIA attributes, keyboard navigation), fully customizable with Tailwind, and owned by your codebase rather than installed as a dependency.

### Tailwind CSS
**Purpose**: Utility-first CSS framework for rapid UI development.  
Tailwind enables building responsive designs directly in JSX with utility classes like `flex`, `pt-4`, `text-center`, eliminating context switching between files, providing consistent spacing/colors through design tokens, and automatically purging unused CSS for minimal bundle sizes.

### Radix UI
**Purpose**: Unstyled, accessible UI primitives for React.  
Radix provides low-level components (Dialog, Dropdown, Select, Tooltip) with complete accessibility (screen reader support, keyboard navigation, focus management) and controlled/uncontrolled APIs, serving as the foundation for Shadcn components while allowing full styling freedom.

### Lucide React
**Purpose**: Icon library with 1000+ consistent, customizable SVG icons.  
Lucide provides a comprehensive icon set for UI elements (user profiles, search bars, navigation, status indicators) with consistent design, tree-shaking for optimal bundle size, and easy customization of size, color, and stroke width.

### TanStack Table (React Table)
**Purpose**: Headless table library for building powerful data grids.  
React Table provides sorting, filtering, pagination, column resizing, and row selection logic without prescribing UI, making it perfect for our leaderboard scoreboards where we need flexible data presentation with custom styling and complex interactions.

### React Hook Form
**Purpose**: Performant form validation library with minimal re-renders.  
React Hook Form manages form state, validation rules (via Zod schemas), and error handling with excellent performance by reducing unnecessary component re-renders, making login/signup forms fast and providing great user experience with inline validation.

### Zod
**Purpose**: TypeScript-first schema validation library.  
Zod defines runtime validation schemas that infer TypeScript types, ensuring form inputs, API responses, and user data match expected formats with type-safe error handling, catching data inconsistencies before they cause bugs.

### Axios
**Purpose**: Promise-based HTTP client for API requests.  
Axios simplifies making REST API calls to our FastAPI backend with automatic JSON transformation, request/response interceptors for adding auth tokens, error handling, and request cancellation, providing a cleaner interface than native fetch API.

### JWT-decode
**Purpose**: Library for decoding JSON Web Tokens on the client side.  
jwt-decode extracts user information (email, role, ID) from JWT tokens stored in localStorage without verifying signatures (verification happens on backend), enabling client-side personalization and role-based UI rendering.

### @react-oauth/google
**Purpose**: Google OAuth integration for React applications.  
This library provides React components and hooks for implementing "Sign in with Google" with minimal configuration, handling the OAuth flow, popup management, and token retrieval while maintaining security best practices.

### date-fns
**Purpose**: Modern JavaScript date utility library.  
date-fns provides functional utilities for formatting dates, calculating time differences, and parsing date strings for displaying competition dates, submission timestamps, and time remaining in competitions with immutable operations and tree-shakeable functions.

### Recharts
**Purpose**: Composable charting library built on React components.  
Recharts enables creating interactive charts (line graphs, bar charts, pie charts) for visualizing competition statistics, user performance trends, and score distributions with declarative API that feels natural in React applications.

### Framer Motion
**Purpose**: Production-ready animation library for React.  
Framer Motion (imported as `motion`) provides smooth, performant animations for UI transitions, page navigation, and interactive elements like expanding competition cards, enhancing user experience with fluid motion and gesture controls.

### Sonner
**Purpose**: Opinionated toast notification library for React.  
Sonner displays non-intrusive toast messages for success confirmations ("Login successful"), error alerts ("Submission failed"), and informational messages with beautiful animations, queuing, and automatic dismissal.

### React Day Picker
**Purpose**: Date picker component for selecting dates.  
React Day Picker provides a customizable calendar interface for selecting competition dates, filtering by date ranges, or scheduling future competitions with accessibility support and localization options.

### @codesandbox/sandpack-react
**Purpose**: Component library for embedding live code editors.  
Sandpack provides an in-browser code editor with syntax highlighting, file management, and live preview for displaying problem descriptions with example code, allowing users to test solutions before submitting or providing interactive tutorials.

### ESLint
**Purpose**: JavaScript/TypeScript linter for identifying code issues.  
ESLint enforces coding standards, detects potential bugs (unused variables, missing dependencies in hooks), and ensures consistent code style across the frontend codebase with auto-fix capabilities and customizable rule sets.

### Jest & React Testing Library
**Purpose**: JavaScript testing framework and React component testing utilities.  
Jest provides the test runner, assertion library, and mocking capabilities, while React Testing Library encourages testing components from a user's perspective (clicking buttons, filling forms) rather than implementation details, ensuring tests remain maintainable.

### Cypress
**Purpose**: End-to-end testing framework for web applications.  
Cypress runs tests in real browsers, simulating complete user workflows (signup → login → solve problem → view leaderboard) with time-travel debugging, automatic screenshots on failures, and visual regression testing to catch bugs before production.

### TypeScript
**Purpose**: Statically typed superset of JavaScript.  
TypeScript catches type errors at compile time, provides excellent IDE support (autocomplete, refactoring, inline documentation), and serves as living documentation through type definitions, reducing runtime errors and improving code maintainability.

---

## DevOps & CI/CD Tools

### GitHub Actions
**Purpose**: CI/CD platform for automated testing and deployment.  
GitHub Actions runs our test suites, linters, and security scans on every pull request, preventing broken code from merging, and automatically deploys passing builds to Railway and Vercel, enabling continuous delivery without manual intervention.

### Docker
**Purpose**: Containerization platform for consistent environments.  
Docker packages our backend application and Judge0 with all dependencies into isolated containers, ensuring identical behavior across development, testing, and production environments while simplifying deployment and horizontal scaling.

### Docker Compose
**Purpose**: Multi-container orchestration tool for local development.  
Docker Compose defines our multi-service architecture (FastAPI backend, PostgreSQL database, Judge0 engine) in a single YAML file, enabling developers to spin up the entire stack with one command for consistent local development environments.

### SonarQube
**Purpose**: Continuous code quality and security analysis platform.  
SonarQube performs static analysis to detect bugs, code smells, security vulnerabilities (SQL injection, XSS), and technical debt, providing quality gates that block merging of substandard code and tracking code quality trends over time.

### Codecov
**Purpose**: Code coverage reporting and analysis tool.  
Codecov integrates with our CI pipeline to track test coverage metrics, comments on pull requests with coverage diffs, and enforces minimum coverage thresholds, ensuring new code is adequately tested before merging.

---

## Security & Configuration

### FastAPI CORS Middleware
**Purpose**: Cross-Origin Resource Sharing configuration for secure API access.  
CORS middleware controls which domains can access our backend API, preventing unauthorized websites from making requests to our server while allowing our frontend (on Vercel) to communicate with the backend (on Railway), protecting against cross-site request forgery.

### Railway Environment Variables
**Purpose**: Secure management of API keys, database credentials, and secrets.  
Railway provides encrypted environment variable storage accessible only to deployed applications, keeping sensitive configuration (JWT secrets, database URLs, API keys) out of source code and enabling different values per environment (staging, production).

### Certifi & urllib3
**Purpose**: SSL/TLS certificate validation and HTTP client libraries.  
These libraries ensure secure HTTPS connections to external APIs by validating SSL certificates, preventing man-in-the-middle attacks, and providing reliable HTTP connection pooling for efficient API communication.

---

## Development Utilities

### python-dateutil & pytz
**Purpose**: Enhanced date/time handling and timezone support.  
python-dateutil extends Python's datetime with relative deltas, flexible parsing, and recurrence rules, while pytz provides IANA timezone database for handling competitions across different timezones accurately.

### class-variance-authority (CVA)
**Purpose**: Utility for creating variant-based component styles.  
CVA enables defining multiple component variants (sizes, colors, states) with TypeScript autocomplete, making it easy to create consistent, reusable component APIs like `<Button variant="primary" size="lg">` while maintaining type safety.

### clsx & tailwind-merge
**Purpose**: Utilities for conditional CSS class management.  
clsx conditionally joins class names (e.g., active states), while tailwind-merge intelligently merges Tailwind classes resolving conflicts (e.g., `px-4 px-2` → `px-2`), essential for component libraries where users pass custom classes.

### next-themes
**Purpose**: Theme management library for dark mode support.  
next-themes provides system preference detection, theme persistence, and smooth transitions between light/dark modes without flashing, enhancing user experience by respecting OS-level appearance preferences.

---

## Tools Summary Table

| Category | Tool | Primary Purpose |
|----------|------|-----------------|
| **Cloud** | Railway | Backend & Judge0 hosting |
| **Cloud** | Vercel | Frontend deployment |
| **Database** | PostgreSQL | Relational data storage |
| **Backend** | FastAPI | REST API framework |
| **Backend** | SQLAlchemy | Database ORM |
| **Backend** | Judge0 | Code execution engine |
| **Backend** | Brevo | Transactional emails |
| **Security** | bcrypt | Password hashing |
| **Security** | JWT | Token-based auth |
| **Security** | Google Auth | OAuth integration |
| **Frontend** | React + TypeScript | UI framework |
| **Frontend** | Vite | Build tool |
| **Frontend** | Shadcn/ui | Component library |
| **Frontend** | Tailwind CSS | Styling framework |
| **Testing** | Pytest | Backend testing |
| **Testing** | Jest | Frontend testing |
| **Testing** | Cypress | E2E testing |
| **Quality** | Ruff | Python linting |
| **Quality** | ESLint | JS/TS linting |
| **Quality** | SonarQube | Code analysis |
| **Quality** | Codecov | Coverage tracking |
| **DevOps** | GitHub Actions | CI/CD pipeline |
| **DevOps** | Docker | Containerization |