### **1. Overview**
- **Objective:**
    - Implement the `AuthenticationManager`, handling `jwt`, `oauth2` (Auth Code+PKCE, OIDC), and `session` types.
    - Integrate with `IStorage`, `INavigation`, State Store, and `TokenRefreshManager`.
    - *Also includes implementing a minimal internal HTTP requester for auth-specific backend calls.*
- **Expected Result:** A robust `AuthenticationManager` configured via `authType`/`storageType`, capable of handling configured auth flows, secure storage, refresh concurrency, and exposing status via `useAuthState` hook.

### **2. Dependency Validation**
- **Pre-Stage Requirements:**
    - Project Setup
    - Platform Abstraction Layer
    - Internal State Management
- **External Dependencies:**
    - Platform Abstraction Layer (internal: `IStorage`, `INavigation`)
    - Internal State Store (internal: setters)
    - `axios` (for the internal requester)
    - CryptoJS (via `cryptoUtils`)
    - Optional RN libs (`react-native-app-auth`, `Linking` via Platform layer)
- **Environment Configurations:**
    - Test endpoints, OAuth credentials, web encryption key provider
    - Global `onError` callback setup mechanism

### **3. Diagrams**
- **Visual Aids:**

    **JWT Login Flow**
    ```mermaid
    sequenceDiagram
        participant App as React App
        participant AuthMgr as AuthenticationManager
        participant Platform as PlatformAbstraction(IStorage)
        participant HTTP as Internal HTTP Requester
        participant Backend as Backend API
        participant StateStore as InternalStateStore

        App->>AuthMgr: login(credentials)
        AuthMgr->>StateStore: Update State (isLoading: true)
        AuthMgr->>HTTP: POST jwtConfig.loginEndpoint
        HTTP->>Backend: Request with credentials
        alt Login Success
            Backend-->>HTTP: JWT Response (accessToken, refreshToken, expiresAt)
            HTTP-->>AuthMgr: AuthResult Data
            AuthMgr->>Platform: secureStore(accessToken)
            AuthMgr->>Platform: secureStore(refreshToken)
            AuthMgr->>AuthMgr: Process AuthResult (e.g., decode userInfo)
            AuthMgr->>StateStore: Update State (isAuthenticated: true, user, tokens, isLoading: false)
            AuthMgr-->>App: Promise<AuthResult> (Resolved)
        else Login Failure
            Backend-->>HTTP: Error Response (e.g., 401)
            HTTP-->>AuthMgr: Error (StandardError)
            AuthMgr->>StateStore: Update State (error, isLoading: false)
            AuthMgr-->>App: Promise<AuthResult> (Rejected with StandardError)
        end
    ```

    **OAuth2 Login Flow (Auth Code + PKCE)**
    ```mermaid
    sequenceDiagram
        participant App as React App
        participant AuthMgr as AuthenticationManager
        participant PlatformNav as PlatformAbstraction(INavigation)
        participant PlatformStore as PlatformAbstraction(IStorage)
        participant HTTP as Internal HTTP Requester
        participant Backend as Backend API (Token Exchange)
        participant OAuthProv as OAuthProvider
        participant StateStore as InternalStateStore

        App->>AuthMgr: initiateOAuth(options)
        AuthMgr->>StateStore: Update State (isLoading: true)
        AuthMgr->>AuthMgr: Generate state, code_verifier
        AuthMgr->>AuthMgr: Calculate code_challenge
        AuthMgr->>PlatformStore: secureStore(code_verifier)
        AuthMgr->>PlatformStore: secureStore(state) // Or sessionStorage for web
        AuthMgr->>AuthMgr: Build Authorization URL (with challenge, state)
        AuthMgr->>PlatformNav: initiateRedirect(authUrl)
        Note over PlatformNav, OAuthProv: User redirects to OAuth Provider, authenticates, consents...
        OAuthProv->>PlatformNav: Redirect back to app (redirectUri?code=...&state=...)
        Note over PlatformNav, AuthMgr: PlatformNav captures redirect via listener
        PlatformNav->>AuthMgr: handleRedirect(callbackUrl)
        AuthMgr->>AuthMgr: Parse code, returnedState from callbackUrl
        AuthMgr->>PlatformStore: secureRetrieve(state)
        AuthMgr->>PlatformStore: secureRetrieve(code_verifier)
        AuthMgr->>PlatformStore: secureRemove(state) // Clean up
        AuthMgr->>PlatformStore: secureRemove(code_verifier) // Clean up
        alt State Valid & Code Present
            AuthMgr->>AuthMgr: validateState(returnedState, storedState)
            AuthMgr->>HTTP: POST oauthConfig.tokenEndpoint (code, verifier, etc.)
            HTTP->>Backend: Token Exchange Request
            Backend-->>HTTP: Token Response (accessToken, refreshToken, idToken, etc.)
            HTTP-->>AuthMgr: AuthResult Data
            AuthMgr->>PlatformStore: secureStore(accessToken)
            AuthMgr->>PlatformStore: secureStore(refreshToken)
            AuthMgr->>AuthMgr: Process AuthResult (OIDC user info)
            AuthMgr->>StateStore: Update State (isAuthenticated: true, user, tokens, isLoading: false)
            AuthMgr-->>App: Promise<AuthResult> (Resolved)
        else State Invalid or Error in Redirect
            AuthMgr->>AuthMgr: Generate StateMismatchError or OAuthError
            AuthMgr->>StateStore: Update State (error, isLoading: false)
            AuthMgr-->>App: Promise<AuthResult> (Rejected with StandardError)
        end
    ```

    **Generic Token Refresh Flow**
    ```mermaid
    sequenceDiagram
        participant Requester as (e.g., HTTP Interceptor)
        participant AuthMgr as AuthenticationManager
        participant RefreshMgr as TokenRefreshManager
        participant PlatformStore as PlatformAbstraction(IStorage)
        participant HTTP as Internal HTTP Requester
        participant Backend as Backend API
        participant StateStore as InternalStateStore
        participant ReqQueue as RequestQueue

        Requester->>AuthMgr: refreshToken()
        AuthMgr->>RefreshMgr: acquireRefreshLock()
        alt Lock Acquired (First Requester)
            RefreshMgr-->>AuthMgr: Lock Granted
            AuthMgr->>StateStore: Update State (operations.isRefreshingToken: true)
            AuthMgr->>PlatformStore: secureRetrieve(refreshToken)
            alt Refresh Token Found
                alt Current AuthType is JWT
                    AuthMgr->>HTTP: POST jwtConfig.refreshEndpoint
                else Current AuthType is OAuth2
                    AuthMgr->>HTTP: POST oauthConfig.tokenEndpoint (grant_type=refresh_token)
                end
                HTTP->>Backend: Refresh Request
                alt Refresh Success
                    Backend-->>HTTP: New Token Response
                    HTTP-->>AuthMgr: New AuthResult Data
                    AuthMgr->>PlatformStore: secureStore(new tokens)
                    AuthMgr->>AuthMgr: Process AuthResult
                    AuthMgr->>StateStore: Update State (tokens, user, isAuthenticated: true)
                    AuthMgr->>StateStore: Update State (operations.isRefreshingToken: false)
                    AuthMgr->>RefreshMgr: releaseRefreshLock(successResult)
                    RefreshMgr-->>Requester: Promise<AuthResult> (Resolved)
                    RefreshMgr->>ReqQueue: processQueue() // Notify queue
                else Refresh Failure (e.g., Invalid Token, Server Error)
                    Backend-->>HTTP: Error Response
                    HTTP-->>AuthMgr: Error (StandardError)
                    AuthMgr->>AuthMgr: Handle Refresh Failure (e.g., logout, clear tokens)
                    AuthMgr->>StateStore: Update State (isAuthenticated: false, error)
                    AuthMgr->>StateStore: Update State (operations.isRefreshingToken: false)
                    AuthMgr->>RefreshMgr: releaseRefreshLock(failureError)
                    RefreshMgr-->>Requester: Promise<AuthResult> (Rejected with StandardError)
                    RefreshMgr->>ReqQueue: clearQueue(failureError) // Notify queue
                end
            else Refresh Token Not Found
                AuthMgr->>AuthMgr: Generate AuthError (Missing Refresh Token)
                AuthMgr->>StateStore: Update State (isAuthenticated: false, error)
                AuthMgr->>StateStore: Update State (operations.isRefreshingToken: false)
                AuthMgr->>RefreshMgr: releaseRefreshLock(authError)
                RefreshMgr-->>Requester: Promise<AuthResult> (Rejected with StandardError)
                RefreshMgr->>ReqQueue: clearQueue(authError) // Notify queue
            end
        else Lock Not Acquired (Concurrent Requester)
            RefreshMgr-->>AuthMgr: Waiting for Lock
            Note over AuthMgr, RefreshMgr: Waits for the shared refresh promise to settle
            RefreshMgr-->>Requester: Returns the same Promise as the first requester
        end
    ```

### **4. Touched Parts**
- **Modules/Files:**
    - `/packages/core/src/auth/index.ts`: Export main `AuthenticationManager` implementation.
    - `/packages/core/src/auth/authManager.ts`: Implement `IAuthenticationManager`, orchestration logic. **Uses the internal HTTP requester.**
    - `/packages/core/src/auth/authManager.ts`:
        - Implement `IAuthenticationManager`, orchestration logic.
        - **Uses the internal HTTP requester.**
        - Includes logic to catch InternalAuthError and map it to StandardError.
    - `/packages/core/src/auth/authConfig.ts`: Define config types.
    - `/packages/core/src/auth/authState.ts`: Define `AuthResult`, `AuthState`, `UserInfo` types.
    - `/packages/core/src/auth/jwt/jwtHandler.ts`: **Uses internal HTTP requester** for login/refresh calls.
    - `/packages/core/src/auth/oauth2/oauth2Handler.ts`: **Uses internal HTTP requester** for token exchange.
    - `/packages/core/src/auth/oauth2/flows/authorizationCode.ts`: Implement Auth Code URL building and token request prep.
    - `/packages/core/src/auth/oauth2/flows/implicit.ts`: Implement Implicit flow URL building and fragment parsing.
    - `/packages/core/src/auth/oauth2/flows/pkce.ts`: Implement PKCE verifier/challenge generation and storage interaction via `IStorage`.
    - `/packages/core/src/auth/oauth2/oidcHandler.ts`: **Uses internal HTTP requester** for ID token parsing, user info extraction, userinfo endpoint call.
    - `/packages/core/src/auth/oauth2/oauthState.ts`: Implement state generation, storage (via `IStorage`), validation.
    - `/packages/core/src/auth/session/sessionHandler.ts`: **Uses internal HTTP requester** for session status check, login/logout trigger logic.
    - `/packages/core/src/auth/tokenRefreshManager.ts`: Implement concurrency control. **Uses internal HTTP requester** for refresh calls (JWT/OAuth2).
    - `/packages/core/src/auth/_internal/httpRequester.ts`:
        - Implement a minimal Axios wrapper/function specifically for internal auth use.
        - Handles basic requests, potentially basic error mapping, maybe minimal token attachment if needed for refresh/userinfo calls, but *no* interceptors for refresh triggering, no queuing, no complex retries.
    - `/packages/core/src/platform/index.ts`: Consumed via `PlatformManager`.
    - `/packages/core/src/state/store.ts`: Consumed to update `AuthState`.
    - `/packages/core/src/state/hooks.ts`: Implement `useAuthState` hook.
    - `/packages/core/src/utils/cryptoUtils.ts`: Used for PKCE hashing/random generation.
    - `/packages/core/src/utils/urlUtils.ts`: Used for OAuth URL building/parsing.
- **Functionalities:**
    - Configuration processing (`configure` method).
    - **Implement and utilize a minimal internal HTTP requester** for auth-related backend communication (JWT login/refresh, OAuth token exchange/refresh, OIDC userinfo, Session check/logout).
    - Login implementation for JWT, OAuth2, Session types.
    - OAuth2 redirect initiation and handling.
    - Secure token storage and retrieval using `IStorage`.
    - Unified, concurrency-safe token refresh mechanism.
    - OIDC ID token processing and user info retrieval.
    - Session status checking.
    - Logout implementation for all auth types (clearing storage, calling endpoints).
    - Updating internal `AuthState` (excluding raw tokens).
    - **Map internal `InternalAuthError`s from auth HTTP requests to `StandardError` (e.g., using a new `AUTH_REQUEST_FAILED` code) before updating state or calling global `onError`.**
    - Providing `useAuthState` hook.
    - Global `onError` callback handling for auth errors.

### **5. API Contracts & Interface Definitions**
- **Public / Cross Module Interfaces:**
```typescript
// --- Configuration Types (/packages/core/src/auth/authConfig.ts) ---

/** Defines the storage strategy for tokens or minimal state. */
export type StorageType = 'memory' | 'secure';

/** Configuration specific to web platform behavior. */
export interface WebSpecificConfig {
  /**
   * REQUIRED if storageType is 'secure' on web.
   * Provides the secret key for encrypting/decrypting data stored in localStorage.
   * IMPORTANT: Securely managing and providing this key is the developer's responsibility.
   * It can be a static string (less secure) or a function returning the key (e.g., derived).
   */
  secureStorageEncryptionKey?: string | (() => Promise<string>);
  // Potentially add other web-specific options here if needed later
}

/** Configuration specific to React Native platform behavior. */
export interface ReactNativeSpecificConfig {
  /** Options for react-native-encrypted-storage or react-native-keychain if used */
  secureStorageOptions?: {
      keychainService?: string; // iOS only: Keychain service name
      keychainAccessibility?: string; // iOS only: Keychain accessibility constant
      // Add other relevant options from the chosen library
  };
  /** If using react-native-app-auth (recommended for OAuth2) */
  appAuthConfig?: any; // Pass configuration options directly to react-native-app-auth if needed
}

/** Configuration for JWT authentication. */
export interface JWTConfig {
  /** Endpoint to exchange credentials for tokens. */
  loginEndpoint: string;
  /** Endpoint to exchange a refresh token for new tokens. */
  refreshEndpoint: string;
}

/** Configuration for a single OAuth2/OIDC provider. */
export interface OAuth2ProviderConfig {
  /** Unique identifier if multiple providers are configured. */
  providerId?: string;
  /** OAuth2 Client ID. */
  clientId: string;
  /** OAuth2 Authorization Endpoint URL. */
  authorizationEndpoint: string;
  /** OAuth2 Token Endpoint URL (for code exchange and refresh). */
  tokenEndpoint: string;
  /** The registered Redirect URI for this client. */
  redirectUri: string;
  /** Array of OAuth2 scopes to request. Include 'openid' for OIDC. */
  scopes: string[];
  /** Optional: OAuth2 End Session Endpoint URL for logout. */
  endSessionEndpoint?: string;
  /** Optional: OIDC UserInfo Endpoint URL. */
  userinfoEndpoint?: string;
  /**
   * Use Proof Key for Code Exchange (PKCE). Defaults to true. Highly recommended.
   * @default true
   */
  usePKCE?: boolean;
  /**
   * Additional parameters to include in the authorization request.
   */
  extraAuthorizeParams?: Record<string, string>;
  /**
   * Additional parameters to include in the token request.
   */
  extraTokenParams?: Record<string, string>;
}

/** Configuration for Server-Side Session (HttpOnly Cookie) based authentication. */
export interface SessionConfig {
  /** Endpoint used to check if the user is currently authenticated (e.g., `/api/me`). Should return user info on success, 401/403 if not authenticated. */
  checkStatusEndpoint: string;
  /** URL or path to initiate the login process (might be a full page redirect or a backend endpoint). */
  loginEndpoint: string;
  /** URL or path to initiate the logout process. */
  logoutEndpoint: string;
}

/** Global configuration for the React API Kit. */
export interface AuthConfig {
  /** The primary authentication method to use. */
  authType: 'jwt' | 'oauth2' | 'session';
  /**
   * The storage strategy for tokens (JWT/OAuth2) or minimal state.
   * @default 'memory' (web), 'secure' (react-native)
   */
  storageType?: StorageType;
  /** Web-specific configuration options. */
  webSpecific?: WebSpecificConfig;
  /** React Native-specific configuration options. */
  reactNativeSpecific?: ReactNativeSpecificConfig;

  /** Configuration for JWT, required if authType is 'jwt'. */
  jwt?: JWTConfig;
  /** Configuration for OAuth2/OIDC, required if authType is 'oauth2'. Can be single or multi-provider. */
  oauth2?: OAuth2ProviderConfig | Record<string, OAuth2ProviderConfig>;
  /** Configuration for Server Sessions, required if authType is 'session'. */
  session?: SessionConfig;

  /**
   * Optional global callback invoked whenever an error occurs within the kit.
   * Useful for centralized error logging/reporting.
   */
  onError?: (error: StandardError) => void;

  /**
   * Buffer time (in seconds) before a token actually expires to attempt a refresh.
   * Prevents requests failing exactly at expiry time.
   * @default 60
   */
  tokenRefreshBuffer?: number;
}

// --- Authentication Result & State Types (/packages/core/src/auth/authState.ts) ---

/** Represents the successful result of an authentication or refresh operation. */
export interface AuthResult {
  /** The access token. */
  accessToken: string;
  /** The refresh token, if applicable. */
  refreshToken?: string;
  /** The ID token, if using OIDC. */
  idToken?: string;
  /** Timestamp (in milliseconds since epoch) when the access token expires. */
  expiresAt: number;
  /** User information, typically decoded from idToken or fetched from userinfo endpoint. */
  userInfo?: Record<string, any>;
  /** Identifier of the OAuth provider used, if applicable. */
  providerId?: string;
}

/** Represents the current authentication state managed internally and exposed via hooks. */
export interface AuthState {
  /** True if the user is considered authenticated, false otherwise. */
  isAuthenticated: boolean;
  /** True if an authentication operation (login, refresh, redirect handling) is in progress. */
  isLoading: boolean;
  /** Timestamp (in milliseconds since epoch) when the current access token expires. */
  expiresAt: number | null;
  /** User information associated with the current session. */
  userInfo: Record<string, any> | null;
  /** The last authentication error that occurred. */
  error: StandardError | null;
  /** Identifier of the active OAuth provider, if applicable. */
  providerId?: string | null;
  /** The authentication type currently configured. */
  authType: 'jwt' | 'oauth2' | 'session' | null; // Null until configured
}

// --- Input Types (/packages/core/src/auth/authConfig.ts or separate file) ---

/** Credentials for password-based JWT login. */
export interface PasswordCredentials {
  username?: string;
  email?: string;
  password?: string;
  [key: string]: any; // Allow other credential fields
}

/** Options for initiating an OAuth2 authorization flow. */
export interface OAuthInitiateOptions {
  /** Identifier of the provider to use (if multiple are configured). */
  providerId?: string;
  /** Optional array of scopes to request, overriding defaults for this specific request. */
  scopes?: string[];
  /** OAuth2 prompt parameter. */
  prompt?: 'none' | 'login' | 'consent' | 'select_account';
  /** Optional login hint. */
  loginHint?: string;
  /** Optional parameters specific to the authorization request. */
  extraParams?: Record<string, string>;
  /** Optional specific redirect URI if needed (must be registered). */
  redirectUri?: string;
}

/** Options for logging out. */
export interface LogoutOptions {
  /** Identifier of the provider to use for OAuth end session endpoint. */
  providerId?: string;
  /** Hint for the OAuth end session endpoint. */
  logoutHint?: string;
  /** Redirect URI after logout for OAuth end session endpoint. */
  postLogoutRedirectUri?: string;
  /** If true, only clear local state/tokens and skip calling any backend/OAuth logout endpoints. */
  localOnly?: boolean;
}

// --- Main Authentication Manager Interface (/packages/core/src/auth/authManager.ts) ---
// define a *basic* internal error type here, pending full implementation in later stage
import { StandardError } from '../http/types';

export interface IAuthenticationManager {
  /** Configures the authentication manager. Should be called once on app startup. */
  configure(config: AuthConfig): void;

  /**
   * Initiates login based on the configured authType.
   * - For 'jwt': Sends credentials to the login endpoint.
   * - For 'oauth2': Starts the OAuth redirect flow (does not return AuthResult directly).
   * - For 'session': Redirects to or calls the session login endpoint.
   */
  login(credentials?: PasswordCredentials): Promise<AuthResult | void>; // Returns void for redirect flows

  /**
   * Initiates the OAuth2 authorization flow. Redirects the user.
   * Throws error if authType is not 'oauth2'.
   */
  initiateOAuth(options?: OAuthInitiateOptions): Promise<void>;

  /**
   * Handles the redirect back from the OAuth2 provider. Parses the URL,
   * validates state, exchanges code for tokens (via backend).
   * Should be called in the component handling the redirect.
   * @param url The full redirect URL (needed for React Native). Web can often infer from window.location.
   * @returns AuthResult on successful code exchange, null if redirect is not auth-related or still processing.
   * @throws StandardError on validation failure or token exchange error.
   */
  handleRedirect(url?: string): Promise<AuthResult | null>;

  /** Performs logout based on configured authType. Clears tokens/state. */
  logout(options?: LogoutOptions): Promise<void>;

  /**
   * Retrieves the current valid access token, attempting refresh if needed and configured.
   * Returns null if not authenticated or refresh fails.
   * Primarily used internally by the HttpClient.
   */
  getToken(): Promise<string | null>;

  /**
   * Manually triggers a token refresh if applicable (JWT/OAuth2 with refresh token).
   * Uses the concurrency-safe mechanism.
   * Returns null if refresh is not possible or fails.
   */
  refreshToken(force?: boolean): Promise<AuthResult | null>;

  /**
   * Checks the current authentication status.
   * - For 'jwt'/'oauth2': Checks for valid, non-expired token locally.
   * - For 'session': Calls the checkStatusEndpoint.
   * Does NOT trigger refresh automatically, use getToken for that.
   */
  isAuthenticated(): Promise<boolean>; // Make async for session checks

  /** Returns the current authentication state synchronously. */
  getAuthState(): AuthState;

  /** Subscribes to changes in the authentication state. Returns an unsubscribe function. */
  onAuthStateChanged(callback: (state: AuthState) => void): () => void;

  // --- Internal methods / properties used by other modules ---
  /** Internal method to signal refresh needed (called by interceptor). */
  _triggerRefresh(): Promise<AuthResult | null>;
  /** Internal property exposing the global error callback. Set via configure(). */
  _globalOnError?: (error: StandardError) => void;
}

// --- Platform Abstraction Interfaces (Consumed by AuthManager) ---
// Defined in earlier stage, but listed here for context:
// interface IStorage { setItem, getItem, removeItem }
// interface INavigation { initiateRedirect, listenForRedirect }
```
- **Internal Interfaces (Used within Auth Module only):**
```typescript
/**
 * Internal HTTP Requester Contract (Defined in /packages/core/src/auth/_internal/httpRequester.ts)
 * This defines the minimal HTTP client needed ONLY for auth operations like
 * JWT login/refresh, OAuth token exchange, OIDC userinfo lookup, and session status checks.
 * It is NOT exported publicly and uses a raw Axios instance internally without
 * the main kit's interceptors, queuing, or complex retry logic.
 */
import { AxiosRequestConfig, Method } from 'axios';
// Use a basic Error or define a minimal internal error type for this stage
// Cannot rely on StandardError from Stage 5 http module yet.
// Let's use a basic structure for now:
interface InternalAuthError extends Error {
  statusCode?: number;
  isNetworkError?: boolean;
  isTimeout?: boolean;
  responseData?: any; // Include response data if available
  requestConfig?: InternalRequestConfig; // Include request config for context
}

/** Configuration for internal auth requests */
export interface InternalRequestConfig {
  url: string;
  method: Method;
  data?: any;
  headers?: Record<string, string>;
  params?: any; // Query parameters
  timeout?: number;
  /** Optional: Attach this bearer token to the request */
  bearerToken?: string;
  /** Optional: Explicitly set if browser credentials (cookies) should be included */
  withCredentials?: boolean;
}

/** The function signature for the internal requester */
export type InternalHttpRequester = <T = any>(config: InternalRequestConfig) => Promise<T>; // Returns response data directly, throws InternalAuthError on failure

/**
 * (Conceptual function signature for the factory creating the requester)
 * Creates and returns the internal HTTP requester function.
 * This function uses a raw Axios instance internally without kit interceptors.
 * It performs basic error mapping to InternalAuthError for consistency.
 */
// export declare function createInternalHttpRequester(): InternalHttpRequester;
```

### **6. Tests**
- **Unit Tests:**
    - Test `AuthManager` orchestration.
    - Test specific handlers (JWT, OAuth2, Session).
    - Test PKCE, OIDC, state logic.
    - Test refresh manager concurrency.
    - **Test internal HTTP requester:** Mock Axios. Verify it makes correct calls (URL, method, data, headers including potential token). Verify basic error handling.
    - Test interactions with mocked `IStorage`, `INavigation`, State Store setters.
    - Test the mapping logic from `InternalAuthError` to `StandardError` within `AuthManager`.
- **Integration Tests:**
    - Test full flows for each `authType` using mocked Platform and mocked *internal HTTP requester*.
    - Test refresh concurrency.
    - Test logout cleanup.
    - Test state updates via `useAuthState` hook, verifying raw tokens are not present.
- **Edge Cases:** Invalid configs, OAuth errors, session endpoint failures, storage failures, refresh token expiry/invalidity, **internal HTTP requester failures (network, timeout, status code)**.
- **Security Tests:** Verify PKCE, state validation, secure storage usage.

### **7. Integration Checkpoints**
- `AuthManager.configure` correctly sets up internal state based on `authType`, `storageType`.
- `AuthManager` correctly uses `IStorage` for storing/retrieving tokens, PKCE verifiers, state based on `storageType`.
- `AuthManager` correctly uses `INavigation` for `initiateOAuth` and `handleRedirect` logic.
- `AuthManager` uses the **internal HTTP requester** for JWT login/refresh, OAuth token exchange, Session status/logout calls.
- `tokenRefreshManager` prevents concurrent refresh calls triggered via `_triggerRefresh` or `refreshToken`.
- Auth state changes (`login`, `logout`, `refresh`, errors) correctly update the internal `store` and are reflected by `useAuthState`.
- Global `onError` hook is called with `StandardError` on auth failures.

### **8. Documentation Deliverables**
- **Internal:** JSDocs for `AuthManager` methods, handlers, refresh manager. Notes on security, concurrency, platform interactions.
- **External:**
    - **Setup Guide:** Detailed `configure(AuthConfig)` explanation covering all `authType`s and `storageType` combinations.
    - **Auth Guides:** Separate guides/examples for JWT, OAuth2, and Session flows (login, logout, handling redirects).
    - **Hook Guide:** `useAuthState` usage.
    - **Security Guide:**
        - **Crucial** section on `storageType` trade-offs, **Web `secure` storage warnings**, secure key management responsibilities.
        - Emphasize that useAuthState does not expose raw tokens.
    - **Platform Guide:** **Crucial** RN Deep Linking setup details (`Info.plist`, `AndroidManifest.xml`, `AppDelegate/MainActivity` examples).
- **Changelog:** Define initial Auth API structure and configuration options.

### **9. Considerations & Notes**
- Security: PKCE, state validation, secure storage defaults/warnings, HTTPS.
- Concurrency: Refresh lock implementation must be robust, rock solid.
- Clear separation between auth type logic.
- Error Handling: Clear `StandardError` propagation for all failure modes.
- Session Checks: Debounce/cache `checkStatusEndpoint` calls in `isAuthenticated`.
- Ensure consistent mapping from `InternalAuthError` to appropriate `StandardError` codes (like `AUTH_REQUEST_FAILED`, `AUTH_SERVICE_UNAVAILABLE`) for external reporting via state or global hook.
- `AuthState` intentionally excludes raw tokens for security; `getToken()` is the sole source for the valid access token.

### **10. Platform-Specific Implementations**
- Logic within `AuthManager` delegates platform-specific actions (storage, navigation) to the Platform Abstraction Layer.
- `authManager` needs to be aware of platform differences handled by the abstraction (e.g., how redirect results are obtained).
- Crypto utils used for PKCE need platform-aware implementation (Web Crypto vs. RN libraries).
