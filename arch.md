# Keycloak Authentication Flow

## Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Frontend as React Frontend<br/>(localhost:5173)
    participant Keycloak as Keycloak Server<br/>(localhost:8080)
    participant Backend as NestJS Backend<br/>(localhost:3000)
    participant DB as Database

    %% Login / Register Flow
    User->>Frontend: Clicks "Sign In" or "Create Account"
    Frontend->>Keycloak: Redirect to Keycloak login/register page<br/>(PKCE + authorization code flow)
    User->>Keycloak: Enters credentials
    Keycloak-->>Frontend: Redirects back with authorization code<br/>(e.g. /dashboard?code=abc123)

    %% Token Exchange (handled by keycloak-js)
    Frontend->>Keycloak: Exchange code for tokens<br/>(POST /token with code + PKCE verifier)
    Keycloak-->>Frontend: Returns access_token + refresh_token

    %% Backend Sync
    Note over Frontend: useEffect detects<br/>keycloak.authenticated = true
    Frontend->>Backend: POST /auth/callback<br/>{ "token": "<access_token>" }
    Backend->>Keycloak: Validate token<br/>(introspect or verify JWT signature)
    Keycloak-->>Backend: Token is valid + user claims

    %% User Sync to DB
    Backend->>DB: Find user by keycloakId (sub)

    alt User exists in DB
        DB-->>Backend: Return existing user
    else User does NOT exist
        Backend->>DB: INSERT new user<br/>(email, firstName, lastName, keycloakId)
        DB-->>Backend: Return created user
    end

    Backend-->>Frontend: 200 OK<br/>{ message: "...", user: { id, email, ... } }

    %% Frontend State Update
    Note over Frontend: AuthContext stores user<br/>Token saved to localStorage
    Frontend-->>User: Shows Dashboard / Profile

    %% Token Refresh (background)
    Note over Frontend,Keycloak: Axios interceptor auto-refreshes<br/>token before each API call<br/>(keycloak.updateToken(30))

    %% Logout
    User->>Frontend: Clicks "Logout"
    Frontend->>Keycloak: Redirect to Keycloak logout
    Note over Frontend: AuthContext clears user<br/>localStorage token removed
    Keycloak-->>Frontend: Redirects to home page (/)
```

## Flow Summary

### 1. Login / Register

- User clicks **Sign In** or **Create Account** on the home page.
- Frontend redirects to **Keycloak** login/register page using the **Authorization Code flow with PKCE** (no client secret needed).
- User enters credentials on Keycloak's page.
- Keycloak redirects back to the frontend (e.g. `/dashboard`) with an **authorization code** in the URL.

### 2. Token Exchange

- `keycloak-js` (via `ReactKeycloakProvider`) automatically exchanges the authorization code for an **access token** and **refresh token**.
- This happens behind the scenes — the token is never exposed in the URL.

### 3. Backend Sync (`POST /auth/callback`)

- `AuthProvider` detects that `keycloak.authenticated` is `true` and a token is available.
- It calls the backend:

  ```
  POST http://localhost:3000/auth/callback
  Content-Type: application/json

  { "token": "<keycloak_access_token>" }
  ```

- The backend:
  1. **Validates** the token with Keycloak (JWT signature verification or introspection).
  2. **Extracts** user claims (`sub`, `email`, `given_name`, `family_name`).
  3. **Looks up** the user in the database by `keycloakId` (`sub`).
  4. If the user **exists** → returns the existing record.
  5. If the user **does not exist** → creates a new record and returns it.

- Response:

  ```json
  {
    "message": "User authenticated and stored successfully",
    "user": {
      "id": 1,
      "email": "test@gmail.com",
      "firstName": "test",
      "lastName": "test",
      "keycloakId": "fe726dd4-7d17-4b45-b18e-43c9a5c0ce82"
    }
  }
  ```

### 4. Frontend State Update

- `AuthContext` stores the returned user in React state.
- The access token is saved to `localStorage` under the key `backend_token`.
- All pages can access the synced user via the `useAuth()` hook.

### 5. Token Refresh

- The Axios interceptor (`src/api/axios.ts`) calls `keycloak.updateToken(30)` before every API request.
- If the token expires within 30 seconds, it is silently refreshed.
- If the refresh fails, the user is redirected to the Keycloak login page.

### 6. Logout

- User clicks **Logout** in the navigation bar.
- `keycloak.logout()` redirects to Keycloak's logout endpoint.
- `AuthContext` clears the user state and removes the token from `localStorage`.
- Keycloak redirects back to the home page (`/`).

## Key Files

| File | Purpose |
|------|---------|
| `src/keycloak.ts` | Keycloak client configuration (realm, clientId, URL) |
| `src/main.tsx` | App entry — wraps with `ReactKeycloakProvider` + `AuthProvider` |
| `src/context/AuthContext.tsx` | Global auth state — `handleBackendCallback`, user, syncing, error |
| `src/api/axios.ts` | Axios instance with token refresh interceptor |
| `src/components/ProtectedRoute.tsx` | Route guard — redirects to Keycloak login if unauthenticated |
| `src/components/NavBar.tsx` | Navigation with logout button |
| `src/pages/HomePage.tsx` | Landing page with Sign In / Create Account |
| `src/pages/ProfilePage.tsx` | Displays synced user profile from AuthContext |
| `src/pages/DashboardPage.tsx` | Dashboard with token info and roles |
