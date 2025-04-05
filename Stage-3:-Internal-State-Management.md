### **1. Overview**
- **Objective:** Implement internal state management using Zustand for kit operational state (auth, network, operations). Expose state via selective React hooks.
- **Expected Result:** An encapsulated Zustand store and exported hooks (`useAuthState`, `useNetworkStatus`, `useOperationState`) providing performant, read-only state access.

### **2. Dependency Validation**
- **Pre-Stage Requirements:** Project setup complete.
- **External Dependencies:** Zustand, React.
- **Environment Configurations:** None specific.

### **3. Diagrams**
- **Visual Aids:**
    ```mermaid
    graph TD
        subgraph ReactApiKitCore
            A["Zustand Store Instance"]
            B["Auth Module"] -- "Calls Setters" --> A
            C["HTTP Module"] -- "Calls Setters" --> A
            D["Polling Module"] -- "Calls Setters" --> A
            E["Platform Module (Network)"] -- "Calls Setters" --> A

            A -- "useStore(selector)" --> F1["useAuthState Hook"]
            A -- "useStore(selector)" --> F2["useNetworkStatus Hook"]
            A -- "useStore(selector)" --> F3["useOperationState Hook"]
        end

        subgraph ConsumingApp
            G["React Component"] -- "Imports & Calls" --> F1
            H["React Component"] -- "Imports & Calls" --> F2
            I["React Component"] -- "Imports & Calls" --> F3
        end

        style A fill:#f9f,stroke:#333
    ```

### **4. Touched Parts**
- **Modules/Files:**
    - `/packages/core/src/state/index.ts`: Export the hooks (`useAuthState`, `useNetworkStatus`, `useOperationState`).
    - `/packages/core/src/state/store.ts`: Define and export the Zustand store using `create`. Define the initial `InternalState`. Implement internal setter actions within the store creator (e.g., `setAuthState: (update) => set(state => ({ auth: { ...state.auth, ...update } }))`). Include a `resetState` action.
    - `/packages/core/src/state/hooks.ts`: Implement the exported hooks using the Zustand store's hook mechanism with selectors (e.g., `const useAuthState = () => useStore(state => state.auth);`). Ensure selectors are stable if needed for complex objects, though Zustand often handles shallow equality well.
    - `/packages/core/src/state/types.ts`: Define `InternalState`, `AuthState`, `NetworkState`, `OperationState` interfaces.
- **Integration Points:**
    - `/packages/core/src/auth/authManager.ts`: Calls store setters for `AuthState`, `operations.isRefreshingToken`.
    - `/packages/core/src/http/interceptors.ts`: Calls store setters for `operations.pendingRequests`.
    - `/packages/core/src/polling/pollingService.ts`: Calls store setters for `operations.activePolls`.
    - `/packages/core/src/platform/react-native/network.ts` & `/packages/core/src/platform/web/network.ts`: Call store setter for `NetworkState`.
- **Functionalities:**
    - Zustand store initialization with defined `InternalState` shape.
    - Implementation of internal setter actions for modifying state slices.
    - Implementation of selective, performant React hooks for state consumption.
    - State reset functionality (e.g., for logout).

### **5. API Contracts & Interface Definitions**

```typescript
// --- State Slice Types (/packages/core/src/state/types.ts) ---

import { StandardError } from '../http/types';
import { ConnectionType } from '../platform/types';

/** State slice for authentication. Raw tokens are intentionally omitted for security. */
export interface AuthState {
  /** True if the user is considered authenticated, false otherwise. */
  isAuthenticated: boolean;
  /** True if an authentication operation (login, refresh, redirect handling) is in progress. */
  isLoading: boolean;
  /** Timestamp (in milliseconds since epoch) when the current access token expires. Null if no token. */
  expiresAt: number | null;
  /** User information associated with the current session (decoded from ID token or /userinfo). */
  userInfo: Record<string, any> | null;
  /** The last authentication error that occurred. Null if no error. */
  error: StandardError | null;
  /** Identifier of the active OAuth provider, if applicable. */
  providerId?: string | null;
  /** The authentication type currently configured ('jwt', 'oauth2', 'session', or null if not configured). */
  authType: 'jwt' | 'oauth2' | 'session' | null;
}

/** State slice for network status. */
export interface NetworkState {
  isOnline: boolean;
  connectionType: ConnectionType | null;
  isConnectionExpensive?: boolean;
}

/** State slice for ongoing operations. */
export interface OperationState {
  /** Count of active HTTP requests initiated via the kit's client. */
  pendingRequests: number;
  /** True if a token refresh operation is currently in progress. */
  isRefreshingToken: boolean;
  /** Array of IDs for currently active polling operations. */
  activePolls: string[];
}

/** The complete shape of the internal state managed by the kit. */
export interface InternalState {
  auth: AuthState;
  network: NetworkState;
  operations: OperationState;
}

// --- Exported Hooks API (/packages/core/src/state/hooks.ts) ---

/**
 * Hook to access the current authentication state (status, user info, error, expiry).
 * Note: Does not return raw tokens for security reasons. Use AuthenticationManager.getToken() if needed.
 * Re-renders the component only when the AuthState slice changes.
 */
export declare function useAuthState(): AuthState;

/**
 * Hook to access the current network connectivity state.
 * Re-renders the component only when the NetworkState slice changes.
 */
export declare function useNetworkStatus(): NetworkState;

/**
 * Hook to access the current operational state (pending requests, refresh status, active polls).
 * Re-renders the component only when the OperationState slice changes.
 */
export declare function useOperationState(): OperationState;

// --- Internal Store API (Conceptual - Implemented using Zustand) ---
// Not directly exposed, but represents the capabilities needed in store.ts

interface InternalStoreActions {
  setAuthState: (state: Partial<AuthState>) => void;
  setNetworkState: (state: NetworkState) => void;
  setOperationsState: (updater: (state: OperationState) => Partial<OperationState>) => void;
  // More granular setters can be added for operations state:
  incrementPendingRequests: () => void;
  decrementPendingRequests: () => void;
  setRefreshingToken: (isRefreshing: boolean) => void;
  addActivePoll: (pollId: string) => void;
  removeActivePoll: (pollId: string) => void;
  /** Resets the state to its initial default values (e.g., on logout). */
  resetState: () => void;
}

// Conceptual: The Zustand store combines state and actions
// type ReactApiKitStore = InternalState & InternalStoreActions;
// const useStore = create<ReactApiKitStore>(...)
```

### **6. Tests**
- **Unit Tests:**
    - Verify `store.ts` initializes with correct default `InternalState`.
    - Test each internal setter function modifies the state as expected (using Zustand's `getState()` for verification).
    - Test `resetState` clears relevant parts of the state.
    - Use `@testing-library/react-hooks` to test `useAuthState`, `useNetworkStatus`, `useOperationState`:
        - Verify they return the correct initial state slice.
        - Verify they return updated state after internal setters are called.
        - **Crucially:** Verify a hook for one slice (e.g., `useNetworkStatus`) does *not* cause a re-render when a different slice (e.g., `auth`) is updated.
- **Integration Tests:**
    - Verify calling `authManager.login/logout/refresh` updates state reflected by `useAuthState`.
    - Verify making requests via `httpClient` updates state reflected by `useOperationState` (`pendingRequests`). Verify refresh triggering updates `isRefreshingToken`.
    - Verify `startPolling`/`stop` updates state reflected by `useOperationState` (`activePolls`).
    - Verify platform network updates trigger state changes reflected by `useNetworkStatus`.

### **7. Integration Checkpoints**
- Zustand store initializes correctly with `InternalState` structure.
- Internal setter actions are correctly implemented and used by Auth, HTTP, Polling, Platform modules.
- Exported hooks provide stable, performant, read-only access to the correct state slices.
- State is properly managed throughout auth lifecycles (login, logout, refresh) and operations (requests, polling).

### **8. Documentation Deliverables**
- **Internal:** Comments in `store.ts` explaining state structure, initial values, selectors, and setter logic.
- **External:**
    - **Guide:** Document the purpose, usage, and update triggers of `useAuthState`, `useNetworkStatus`, `useOperationState`.
    - **Examples:** Show components using the hooks to display status or make conditional UI choices.
    - **Clarity:**
        - Update useAuthState documentation to clarify it provides status, user info, expiry but not raw tokens. Direct users to AuthenticationManager.getToken() for actual token retrieval if necessary, explaining the security reasoning.
        - Emphasize this state is internal to the kit's operation and status reporting, not for general application state.
- **Changelog:** Document the APIs of the exported hooks.

### **9. Considerations & Notes**
- Simplicity: Keep `InternalState` minimal and focused on essential operational status.
- Performance: Leverage Zustand's selective subscriptions via hooks.
- Encapsulate store mutation logic within internal setters.
- Ensure `resetState` completely cleans up relevant state on logout.

### **10. Platform-Specific Implementations**
- None. Zustand and React Hooks are platform-agnostic.
