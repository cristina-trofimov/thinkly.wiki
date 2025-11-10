# implemented flows

---

# Flow 1: Past Leaderboard Flow

## Overview
This flow retrieves and displays historical competition leaderboards with participant rankings, scores, and performance metrics.

## Flow Architecture

**Backend → Frontend → UI Rendering**

---

## Implementation Details

### 1. Backend API Endpoint [leaderboards_api.py](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/leaderboards_api.py)
- **Route**: `GET /leaderboards/`
- **Location**: [leaderboards_api.py - Line 17](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/leaderboards_api.py#17)
- **Database Operations**:
  - Fetches all competitions: `get_all_competitions(db)` - [Line 18](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/leaderboards_api.py#18)
  - For each competition, retrieves scoreboards: `get_scoreboard_for_competition(db, comp.competition_id)` - [Line 21](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/leaderboards_api.py#21)
  - Queries user results: `db.query(UserResult).get((s.user_id, s.competition_id))` - [Line 26](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/leaderboards_api.py#26)
  
- **Data Transformation**: Aggregates competition data with participant details:
```python
  {
    "id": str(comp.competition_id),
    "name": comp.name,
    "date": comp.date.strftime("%Y-%m-%d"),
    "participants": [{
      "name": f"{s.user.first_name} {s.user.last_name}",
      "points": s.total_score or 0,
      "problemsSolved": ur.problems_solved if ur else 0,
      "totalTime": f"{ur.total_time:.1f} min" if ur else "0.0 min"
    }]
  }
```

### 2. Frontend Data Fetching [Leaderboards.tsx](http://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/Leaderboards.tsx)
- **API Call**: [Lines 30-45](http://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/Leaderboards.tsx#30)
- **Method**: `fetch()` with credentials included for authentication
- **State Management**: Stores competitions in React state - [Line 28](http://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/Leaderboards.tsx#28)
- **Client-Side Features**:
  - **Search filtering**: Filter by competition name - [Lines 48-49](http://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/Leaderboards.tsx#48)
  - **Date sorting**: Sort by date (ascending/descending) - [Lines 50-54](http://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/Leaderboards.tsx#50)

### 3. UI Components

#### A. Search and Filter Bar [SearchAndFilterBar.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/SearchAndFilterBar.tsx)
- Provides search input and date sorting dropdown

#### B. Competition Card [CompetitionCard.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/CompetitionCard.tsx)
- **Visual States**:
  - **Upcoming competitions** (no participants): Blue background with "Upcoming" badge - [Lines 36-40](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/CompetitionCard.tsx#36)
  - **Past competitions** (with participants): Gray background with expand/collapse functionality - [Lines 14-16](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/CompetitionCard.tsx#14)
- **Interaction**: Click to expand/collapse scoreboard - [Line 44](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/CompetitionCard.tsx#44)

#### C. Scoreboard Data Table [ScoreboardDataTable.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/ScoreboardDataTable.tsx)
- **Columns**:
  - Rank (with visual indicator) - [Lines 68-72](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/ScoreboardDataTable.tsx#68)
  - Name - [Lines 73-77](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/ScoreboardDataTable.tsx#73)
  - Total Points - [Lines 78-81](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/ScoreboardDataTable.tsx#78)
  - Problems Solved - [Lines 82-85](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/ScoreboardDataTable.tsx#82)
  - Total Time - [Lines 86-89](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/ScoreboardDataTable.tsx#86)
- **Visual Ranking**: Top 3 participants get colored backgrounds (yellow/gray/orange) - [Lines 63-68](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/leaderboards/ScoreboardDataTable.tsx#63)

---

## Data Flow Summary
```
Database (Competitions, Scoreboards, Users, UserResults)
    ↓
Backend API: GET /leaderboards/
    ↓
JSON Response with aggregated competition data
    ↓
Frontend: Leaderboards.tsx (fetch & state management)
    ↓
SearchAndFilterBar (user filters data)
    ↓
CompetitionCard (displays each competition)
    ↓
ScoreboardDataTable (renders participant rankings)
```

---

## Key Features
- **No third-party APIs** - All data sourced from your own database  
- **Complete CRUD operations** - Reading competitions, scoreboards, users, and results  
- **Client-side filtering** - Search and sort without additional API calls  
- **Responsive UI** - Expandable cards with visual ranking indicators  
- **Authentication support** - Uses credentials for secure access


# Flow 2: Authentication Flow (Login, Signup, and Logout)

## Overview
This flow handles user authentication including traditional email/password signup and login, Google OAuth integration, JWT token management, and secure logout with token revocation.

## Flow Architecture

**Frontend Forms → API Endpoints → JWT Token Management → Protected Routes**

---

## Implementation Details

### 1. Backend Authentication API [authentification.py](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py)

#### A. Database & User Management

**Database Helper Functions**:
- **`get_db()`** - Database session management - [Lines 44-49](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#44)
- **`get_user_by_email(db, email)`** - Query user by email - [Line 51](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#51)
- **`create_user(db, ...)`** - Create new user with password hashing - [Lines 54-71](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#54)
  - Supports role-based creation (user/owner)
  - Enforces single owner constraint
  - Stores bcrypt hashed passwords in `salt` field

#### B. JWT Token Management

**Token Creation & Validation**:
- **`create_access_token(data, expires_delta)`** - Generate JWT with expiration - [Lines 74-81](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#74)
  - Default expiration: 180 minutes - [Line 21](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#21)
  - Includes unique JWT ID (jti) for revocation support
  - Algorithm: HS256 - [Line 20](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#20)

- **`decode_access_token(token)`** - Validate and decode JWT - [Lines 83-90](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#83)
  - Checks token blocklist for revoked tokens
  - Raises HTTPException for invalid/expired tokens

**User Context Functions**:
- **`get_current_user(request)`** - Extract user from Bearer token - [Lines 92-98](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#92)
- **`role_required(required_role)`** - Role-based access control decorator - [Lines 100-105](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#100)

**Token Blocklist**:
- In-memory set for revoked tokens - [Line 18](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#18)
- Used for logout functionality

#### C. Authentication Endpoints

**1. Signup** - `POST /auth/signup`
- **Location**: [Lines 108-113](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#108)
- **Request Body**: `SignupRequest` (firstName, lastName, email, password, username) - [Lines 26-31](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#26)
- **Process**:
  1. Check if user exists
  2. Hash password with bcrypt - [Line 111](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#111)
  3. Create user in database
- **Response**: `{"message": "User created"}`

**2. Login** - `POST /auth/login`
- **Location**: [Lines 115-121](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#115)
- **Request Body**: `LoginRequest` (email, password) - [Lines 33-35](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#33)
- **Process**:
  1. Fetch user by email
  2. Verify password with bcrypt - [Line 118](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#118)
  3. Generate JWT token with user data
- **Response**: `{"token": "<JWT>"}`
- **Token Payload**: `{"sub": email, "role": type, "id": user_id}` - [Line 120](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#120)

**3. Google OAuth** - `POST /auth/google-auth`
- **Location**: [Lines 125-139](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#125)
- **Request Body**: `GoogleAuthRequest` (credential) - [Lines 37-38](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#37)
- **Process**:
  1. Verify Google OAuth token - [Line 128](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#128)
  2. Extract email and name from Google payload
  3. Create user if doesn't exist (auto-registration)
  4. Generate JWT token
- **Response**: `{"token": "<JWT>"}`
- **Environment Variable**: `GOOGLE_CLIENT_ID` - [Line 123](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#123)

**4. Get Profile** - `GET /auth/profile`
- **Location**: [Lines 141-147](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#141)
- **Authentication**: Requires valid JWT (Bearer token)
- **Process**:
  1. Decode JWT to get user email
  2. Fetch user from database
- **Response**: `{"id": user_id, "email": email, "role": type}`

**5. Logout** - `POST /auth/logout`
- **Location**: [Lines 150-164](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#150)
- **Authentication**: Requires valid JWT
- **Process**:
  1. Extract JWT from Authorization header
  2. Decode to get `jti` (JWT ID)
  3. Add `jti` to blocklist for revocation
- **Response**: `{"msg": "Successfully logged out"}`

**6. Admin Dashboard** - `GET /auth/admin/dashboard` *(Example Protected Route)*
- **Location**: [Lines 166-168](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#166)
- **Authentication**: Requires "admin" role
- **Response**: `{"message": "Welcome to the admin dashboard"}`

---

### 2. Frontend Implementation

#### A. Login Page [LogInPage.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/views/LogInPage.tsx)
- **Layout**: Two-column grid with form on left, branding image on right
- **Components**:
  - Thinkly logo header
  - `LoginForm` component
  - SCS logo background (hidden on mobile)

#### B. Signup Page [SignupPage.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/views/SignupPage.tsx)
- **Layout**: Centered single-column form
- **Components**: `SignupForm` component

#### C. Login Form [LogInForm.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx)

**Features**:
- **Traditional Login**: Email + password - [Lines 42-62](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#42)
- **Google OAuth**: One-click sign-in with Google - [Lines 64-89](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#64)
- **Error Handling**: Display authentication errors - [Lines 55-57](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#55)
- **Loading States**: Disabled button during authentication - [Line 155](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#155)

**Traditional Login Process**:
1. User submits email/password - [Line 42](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#42)
2. Call `login()` API - [Line 47](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#47)
3. Store JWT in localStorage - [Line 48](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#48)
4. Decode token to extract user info - [Line 52](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#52)
5. Navigate to `/app/home` - [Line 57](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#57)

**Google Login Process**:
1. Google returns credential - [Line 70](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#70)
2. Call `googleLogin()` API - [Line 76](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#76)
3. Store JWT in localStorage - [Line 78](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#78)
4. Decode and navigate - [Lines 80-83](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#80)

**UI Components**:
- Email input field - [Lines 135-144](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#135)
- Password input field - [Lines 145-154](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#145)
- Submit button with loading state - [Lines 155-157](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#155)
- Google Login button - [Lines 158-161](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#158)
- Link to signup page - [Lines 163-171](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/LogInForm.tsx#163)

#### D. Signup Form [SignupForm.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx)

**Features**:
- **Multi-field Form**: First name, last name, email, password, confirm password
- **Password Validation**: Client-side password matching - [Lines 35-38](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#35)
- **Auto-Login**: Automatically logs in after successful signup - [Lines 48-67](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#48)
- **Error Display**: Shows validation and API errors - [Line 133](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#133)

**Signup Process**:
1. User fills form fields - [Lines 81-129](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#81)
2. Validate password match - [Lines 35-38](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#35)
3. Call `signup()` API - [Lines 41-47](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#41)
4. Automatically call `login()` - [Line 51](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#51)
5. Store token and navigate - [Lines 56-63](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#56)

**Form Fields**:
- First Name - [Lines 81-91](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#81)
- Last Name - [Lines 93-103](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#93)
- Email - [Lines 105-118](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#105)
- Password - [Lines 120-129](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#120)
- Confirm Password - [Lines 131-140](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/components/forms/SignupForm.tsx#131)

#### E. Auth API Client [auth.tsx](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx)

**API Functions**:

**1. `login(data)`** - Traditional login
- **Location**: [Lines 8-11](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx#8)
- **Endpoint**: `POST /auth/login`
- **Returns**: `LoginResponse` with token

**2. `signup(data)`** - User registration
- **Location**: [Lines 13-15](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx#13)
- **Endpoint**: `POST /auth/signup`
- **Returns**: void (success/failure)

**3. `googleLogin(credential)`** - Google OAuth
- **Location**: [Lines 17-20](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx#17)
- **Endpoint**: `POST /auth/google-auth`
- **Returns**: `LoginResponse` with token

**4. `getProfile()`** - Fetch user profile
- **Location**: [Lines 22-35](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx#22)
- **Endpoint**: `GET /auth/profile`
- **Authentication**: Requires Bearer token from localStorage
- **Returns**: `UserProfile` object

**5. `logout()`** - Logout and revoke token
- **Location**: [Lines 37-57](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx#37)
- **Endpoint**: `POST /auth/logout`
- **Authentication**: Requires Bearer token
- **Process**:
  1. Send token to backend for revocation - [Lines 43-49](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx#43)
  2. Remove token from localStorage - [Line 52](https://github.com/cristina-trofimov/thinkly/blob/main/frontend/src/api/auth.tsx#52)

---

### 3. Security Features

#### Password Security
- **Hashing**: bcrypt with auto-generated salt - [Line 111 in authentification.py](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#111)
- **Verification**: bcrypt password comparison - [Line 118 in authentification.py](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#118)

#### JWT Security
- **Secret Key**: Environment variable `JWT_SECRET_KEY` - [Line 19](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#19)
- **Expiration**: 180-minute token lifetime - [Line 21](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#21)
- **Unique Token IDs**: Each token has unique `jti` for revocation - [Line 79](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#79)
- **Token Blocklist**: Prevents reuse of logged-out tokens - [Lines 18, 87, 162](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#18)

#### Google OAuth Security
- **Token Verification**: Google's `id_token.verify_oauth2_token()` - [Line 128](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#128)
- **Client ID Validation**: Ensures token is for your application - [Line 123](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#123)

#### Authorization
- **Bearer Token**: Standard HTTP Authorization header - [Line 93](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#93)
- **Role-Based Access**: `role_required()` decorator for protected routes - [Lines 100-105](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#100)
- **Token Validation**: Every protected route validates token - [Line 88](https://github.com/cristina-trofimov/thinkly/blob/main/backend/src/endpoints/authentification.py#88)

---

## Data Flow Summary

### Signup Flow
```
User fills form (SignupForm.tsx)
    ↓
POST /auth/signup with credentials
    ↓
Backend hashes password with bcrypt
    ↓
User created in database
    ↓
Auto-login: POST /auth/login
    ↓
JWT token returned
    ↓
Token stored in localStorage
    ↓
Navigate to /app/home
```

### Traditional Login Flow
```
User enters email/password (LogInForm.tsx)
    ↓
POST /auth/login
    ↓
Backend validates credentials
    ↓
JWT token generated with user data
    ↓
Token stored in localStorage
    ↓
Decode token to extract user info
    ↓
Navigate to /app/home
```

### Google OAuth Flow
```
User clicks "Sign in with Google"
    ↓
Google OAuth popup
    ↓
Google returns credential token
    ↓
POST /auth/google-auth with credential
    ↓
Backend verifies with Google servers
    ↓
Auto-create user if doesn't exist
    ↓
JWT token generated
    ↓
Token stored in localStorage
    ↓
Navigate to /app/home
```

### Logout Flow
```
User initiates logout
    ↓
POST /auth/logout with Bearer token
    ↓
Backend extracts JWT ID (jti)
    ↓
Add jti to blocklist
    ↓
Token removed from localStorage
    ↓
User redirected to login
```

### Protected Route Access
```
User requests protected resource
    ↓
Frontend sends request with Bearer token
    ↓
Backend extracts and validates token
    ↓
Check if token in blocklist (revoked)
    ↓
Verify token signature and expiration
    ↓
Extract user role from token
    ↓
Authorize based on required role
    ↓
Return protected resource
```

---

## Key Features

- **Multiple Authentication Methods**: Email/password and Google OAuth  
- **Secure Password Storage**: bcrypt hashing with salts  
- **JWT Token Management**: Secure token generation with expiration  
- **Token Revocation**: Logout invalidates tokens via blocklist  
- **Role-Based Access Control**: Admin/user role enforcement  
- **Auto-Registration**: Google users automatically created  
- **Error Handling**: Comprehensive error messages for users  
- **Loading States**: UI feedback during authentication  
- **Auto-Login After Signup**: Seamless user experience  
- **Protected Routes**: Middleware for authenticated endpoints  
- **Type Safety**: TypeScript types for all API contracts

---

## Environment Variables Required
```bash
JWT_SECRET_KEY=your-secret-key-here
GOOGLE_CLIENT_ID=your-google-client-id-here
```

---

## API Endpoints Summary

| Endpoint | Method | Auth Required | Purpose |
|----------|--------|---------------|---------|
| `/auth/signup` | POST | No | Create new user account |
| `/auth/login` | POST | No | Email/password authentication |
| `/auth/google-auth` | POST | No | Google OAuth authentication |
| `/auth/profile` | GET | Yes | Get current user profile |
| `/auth/logout` | POST | Yes | Revoke JWT token |
| `/auth/admin/dashboard` | GET | Yes (Admin) | Protected admin route example |


**3- Homepage flow**