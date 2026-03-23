# Backend
## Use routers to organize endpoints by resource.
Organizing endpoints using FastAPI routers is considered a best practice because it promotes **modularity, readability, and maintainability**. By separating functionality into distinct routers, each feature can be developed, tested, and modified independently without affecting unrelated parts of the application, which also facilitates scalability as the project grows.

In this project, this practice was implemented by creating separate modules for authentication `authentification.py`, email handling `send_email.py`, leaderboards `leaderboards_api.py`, and questions `questions_api.py`. Each module defines its own `APIRouter`, which is then included in the main application with a clear prefix like `/auth`, `/email`, `/leaderboards`,and `/questions` ensuring a clean and organized API structure.

This implementation can be seen in [main.py](https://github.com/cristina-trofimov/thinkly/blob/36047d2edf4c44d50a4e03a318e6b0247c33aa2d/backend/src/main.py#L39)


## Keep models separate from database schemas.
Keeping models separate from database schemas is a recommended practice because it ensures a clear distinction between **how data is represented in the application** and **how it is stored in the database**. This separation enhances **code maintainability, readability, and flexibility**, allowing changes in the API’s data validation or serialization without directly affecting the database structure.

In this project, this practice is implemented by defining **Pydantic models** in the `models/schema.py` file, which are used for input validation and response serialization, while database interactions and schemas are managed separately in the `endpoints` folder. This approach ensures that API data contracts remain independent from the underlying database structure.

<img width="540" height="749" alt="image" src="https://github.com/user-attachments/assets/0507ee04-1c32-4af0-a9cd-522df40ded93" />

## Secure endpoints with OAuth2 / JWT.
Securing endpoints with OAuth2 and JWT is a good practice because it ensures safe and scalable authentication. OAuth2 offers a standard way for users to access resources without exposing their passwords, while JWT provides a compact, signed token that proves identity and permissions. This approach strengthens security, prevents unauthorized access, and lets servers remain stateless, improving performance and flexibility across different systems.

In this project, OAuth2 and JWT work together to manage authentication and authorization. When a user logs in or signs in with Google, the server issues a signed JWT that includes their email, role, and expiration time. Each request to protected endpoints uses this token for verification. The system checks its validity, expiry, and role to control access. Passwords are stored securely with bcrypt, and the logout feature adds used tokens to a blocklist. Sensitive keys and configuration values are safely stored in environment variables.

This implementation can be seen in [authorisation.py](https://github.com/cristina-trofimov/thinkly/blob/36047d2edf4c44d50a4e03a318e6b0247c33aa2d/backend/src/endpoints/authentification.py#L1)

## Use environment variables for secrets & DB URLs.
Using environment variables for secrets and database URLs is a good practice because it separates sensitive configuration data from source code. This prevents accidental exposure of secret keys, database credentials, or API tokens in public repositories. It also allows different environments—such as development, testing, and production—to use separate configurations without changing the codebase. Managing secrets through environment variables strengthens application security, improves maintainability, and supports deployment flexibility across servers and platforms.

In this project, environment variables are used to securely store values like the JWT secret key and Google client ID. These secrets are defined in a .env file and loaded at runtime with the `load_dotenv()` function. The application reads values using `os.getenv()` for keys such as `JWT_SECRET_KEY` and `GOOGLE_CLIENT_ID`, keeping them hidden from the source code. This ensures sensitive information like encryption keys and external authentication credentials remain protected and easily configurable without modifying the project’s main logic.

This implementation can be seen in [authorisation.py](https://github.com/cristina-trofimov/thinkly/blob/36047d2edf4c44d50a4e03a318e6b0247c33aa2d/backend/src/endpoints/authentification.py#L123)

# Frontend
## Keep shadcn UI components reusable and avoid inline styles.
Keeping shadcn UI components reusable and avoiding inline styles is a best practice that promotes maintainable, scalable, and consistent UI development. Reusable components allow to build interfaces using modular building blocks that can be customized and reused throughout the application. This reduces code duplication, streamlines updates, and ensures uniform design. Avoiding inline styles in favor of utility classes or shared styles maintains consistency and makes theming and style changes easier to manage across the whole app. It also improves readability and separates concerns by decoupling styling from component logic.

This practice is implemented by using shadcn UI components like `Button`, `Card`, `Input`, and other shared components rather than creating custom UI directly in each place. Styling is handled through Tailwind CSS utility classes passed via className props instead of inline style attributes. The component composition pattern and centralized imports from `@/components/ui` ensure that UI parts remain modular and reusable. This structure prevents style duplication and keeps the UI cohesive, making it easier to maintain and update as the application evolves.

This practice can be seen in [LoginPage.tsx](https://github.com/cristina-trofimov/thinkly/blob/36047d2edf4c44d50a4e03a318e6b0247c33aa2d/frontend/src/components/forms/LogInForm.tsx#L152)

## Use props typing (TypeScript) for reliability.
Using props typing in TypeScript for React components is a reliable practice because it brings static type checking, better autocompletion, and early detection of bugs to frontend development. By specifying exact shapes and types for component props, TypeScript helps prevent runtime errors caused by incorrect or missing values and makes the codebase easier to maintain and refactor. It also improves documentation, as the expected props are clearly defined, which is especially valuable in teamwork and larger projects.​

In the `LoginForm` component props are typed using React.ComponentProps<"div">, ensuring the component only accepts valid div props and custom properties. This typing enforces proper usage patterns, for example, passing a className or other div-related attributes—and helps both code editors and build tools provide intelligent suggestions and warnings. The use of TypeScript also extends to API payloads (`LoginRequest`, `DecodedToken`), making every interaction strictly typed and reducing the chance of bugs or misuse at both component and application levels.

This practice can be seen in [LoginForm.tsx](https://github.com/cristina-trofimov/thinkly/blob/36047d2edf4c44d50a4e03a318e6b0247c33aa2d/frontend/src/components/forms/LogInForm.tsx#L28)

## Keep a single API client for all calls.
Keeping a single API client for all calls is a best practice because it centralizes the configuration, error handling, and authentication logic, making the codebase more maintainable and consistent. When API calls are scattered across the application without a unified client, duplication of setup (such as base URLs and headers) and error handling increases, which can lead to bugs and inconsistent behavior. Centralizing API calls also makes it easier to update endpoints or authentication methods because changes only need to be made in one place. Furthermore, a single API client supports features like request interception for adding tokens or handling expiration globally, which improves security and user experience.

In this project, the practice is implemented by creating an `axiosClient` instance configured with a base URL determined dynamically from the environment (supporting Vite and Jest). The client automatically adds JSON headers and includes an interceptor that attaches the user's JWT token from localStorage to each request for authorization. Another response interceptor handles expired or invalid tokens by clearing storage and redirecting to the login page. All API functions in `src/api/auth.ts` then use this shared client instance to make requests, ensuring consistent authentication, error handling, and API access pattern throughout the app. This approach reduces code duplication, eases maintenance, and centralizes critical request logic.

The axios setup can be seen in [axiosClient.tsx](https://github.com/cristina-trofimov/thinkly/blob/36047d2edf4c44d50a4e03a318e6b0247c33aa2d/frontend/src/lib/axiosClient.tsx#L1).
The use of the `axiosClient` can be seen in [auth.tsx](https://github.com/cristina-trofimov/thinkly/blob/36047d2edf4c44d50a4e03a318e6b0247c33aa2d/frontend/src/api/auth.tsx#L9)

## Use Pre-defined Colours
Using the pre-defined colours found in `frontend/src/index.css` instead of hardcoded HEX codes will allow the UI to look more consistent. This will also facilitate when switching themes (light mode to dark mode).
