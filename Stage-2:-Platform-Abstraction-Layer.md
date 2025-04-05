### **1. Overview**
- **Objective:** Implement platform-specific abstractions for secure storage (`IStorage`), authentication navigation (`INavigation`), and network status (`INetworkInfo`).

- **Expected Result:** A `PlatformManager` providing consistent interfaces (`IStorage`, `INavigation`, `INetworkInfo`) with underlying Web/React Native implementations using designated libraries (CryptoJS, EncryptedStorage, AppAuth/Linking, NetInfo), allowing core modules (Auth, HTTP, Polling) to operate consistently across environments.

### **2. Dependency Validation**
- **Pre-Stage Requirements:** Project Setup complete.
- **External Dependencies:**
    - Web: CryptoJS (for `secure` storage encryption).
    - React Native (Optional Peer Dependencies - ensure they are installed in a test RN environment):
        - `@react-native-community/netinfo`
        - `react-native-encrypted-storage`
        - `react-native-linking`
        - `react-native-app-auth` (for `INavigation`).
- **Environment Configurations:** 
    - RN native module linking needs to be functional in a test environment.
    - Deep linking URI scheme needs to be defined for testing RN OAuth redirects.
    - A mechanism to provide the `secureStorageEncryptionKey` for web testing is needed.

### **3. Diagrams**
- **Visual Aids:**

    **Platform Abstraction Architecture**
    ```mermaid
    graph TD
        subgraph ReactApiKitCore
            A["Platform Manager"] -- "Detects" --> P{"Platform (Web/RN)"}
            A -- "Provides" --> IStorage{"IStorage"}
            A -- "Provides" --> INav{"INavigation"}
            A -- "Provides" --> INetwork{"INetworkInfo"}

            P -- "Determines" --> WebImpl["Web Implementations"]
            P -- "Determines" --> RNImpl["React Native Implementations"]

            WebImpl --> WebStore["WebStorage (Memory / LocalStorage+CryptoJS)"]
            WebImpl --> WebNav["WebNavigation (window.location)"]
            WebImpl --> WebNet["WebNetworkInfo (navigator)"]

            RNImpl --> RNStore["RNStorage (EncryptedStorage)"]
            RNImpl --> RNNav["RNNavigation (AppAuth / Linking)"]
            RNImpl --> RNNet["RNNetworkInfo (NetInfo)"]

            IStorage -.-> WebStore
            IStorage -.-> RNStore
            INav    -.-> WebNav
            INav    -.-> RNNav
            INetwork -.-> WebNet
            INetwork -.-> RNNet
        end

        subgraph CoreModules
            direction LR
            AuthModule["Auth Module"]
            HTTPModule["HTTP Module"]
            PollingModule["Polling Module"]
        end

        AuthModule -- "Uses" --> IStorage
        AuthModule -- "Uses" --> INav
        HTTPModule -- "Uses" --> INetwork
        PollingModule -- "Uses" --> INetwork

        style A fill:#f9f,stroke:#333
    ```

### **4. Touched Parts**
- **Modules/Files:**
    - `/packages/core/src/platform/index.ts`: Implement and export the `PlatformManager` instance/factory.
    - `/packages/core/src/platform/manager.ts`: Implement platform detection logic. Implement `PlatformManager` class/object providing `getStorage`, `getNavigation`, `getNetworkInfo` methods which return the correct platform instance.
    - `/packages/core/src/platform/types.ts`: Define `IStorage`, `INavigation`, `INetworkInfo` interfaces, `PlatformType`, `ConnectionType`, `NetworkState`, `RedirectResultCallback` types.
    - `/packages/core/src/utils/cryptoUtils.ts`: Implement AES encryption/decryption using CryptoJS (for web storage), secure random string generation.
    - `/packages/core/src/platform/web/storage.ts`: Implement `IStorage` for web: `memory` strategy using simple object; `secure` strategy using `localStorage` and `cryptoUtils` (requires key).
    - `/packages/core/src/platform/web/navigation.ts`: Implement `INavigation` for web: `initiateRedirect` (`window.location.assign`); `listenForRedirect` (URL parsing on load/focus).
    - `/packages/core/src/platform/web/network.ts`: Implement `INetworkInfo` for web: Use `navigator.onLine`, online/offline events, `navigator.connection` if available.
    - `/packages/core/src/platform/react-native/storage.ts`: Implement `IStorage` for RN: `memory` strategy; `secure` strategy using `react-native-encrypted-storage`. Handle potential errors from the native module.
    - `/packages/core/src/platform/react-native/navigation.ts`: Implement `INavigation` for RN: Preferred implementation using `react-native-app-auth` (`authorize`, handling result). Fallback using `Linking.openURL` and `Linking` events/`getInitialURL`. Handle errors.
    - `/packages/core/src/platform/react-native/network.ts`: Implement `INetworkInfo` for RN: Use `@react-native-community/netinfo` (`fetch`, `addEventListener`). Map results to common types. Handle errors and listener cleanup.
- **Functionalities:**
    - Runtime platform detection.
    - Provision of platform-specific implementations through a unified manager.
    - `IStorage`: Secure set/get/remove (memory or persistent+encrypted).
    - `INavigation`: OAuth redirect initiation and callback listening/capture.
    - `INetworkInfo`: Current network status query and subscription to changes.
    - Error handling for underlying platform API failures.

### **5. API Contracts & Interface Definitions**

```typescript
// --- Platform Types (/packages/core/src/platform/types.ts) ---
import { StandardError } from '../http/types'; // Assuming defined later

/** Type representing the storage strategy */
export type StorageType = 'memory' | 'secure';

/** Type representing the detected runtime platform. */
export type PlatformType = 'web' | 'react-native';

/** Type representing the network connection type. */
export type ConnectionType = 'wifi' | 'cellular' | 'ethernet' | 'bluetooth' | 'wimax' | 'vpn' | 'other' | 'unknown' | 'none';

/** Represents the current network state. */
export interface NetworkState {
  /** True if the device has an active network connection. */
  isOnline: boolean;
  /** The type of the current network connection. Null if offline or undetermined. */
  connectionType: ConnectionType | null;
  /** Optional: Indicates if the current connection is likely expensive (cellular). */
  isConnectionExpensive?: boolean; // Provided by some APIs like NetInfo
}

/** Callback function for network state changes. */
export type NetworkChangeCallback = (state: NetworkState) => void;

/** Callback function for redirect results. URL is null if no relevant redirect detected. */
export type RedirectResultCallback = (url: string | null, error?: StandardError) => void;

// --- Platform Interfaces (/packages/core/src/platform/types.ts) ---

/** Interface for securely storing and retrieving string data. */
export interface IStorage {
    /**
     * Securely stores a string value associated with a key.
     * Handles encryption automatically for 'secure' storage type.
     * @param key The key under which to store the value.
     * @param value The string value to store.
     */
    setItem(key: string, value: string): Promise<void>;

    /**
     * Retrieves a securely stored string value.
     * Handles decryption automatically for 'secure' storage type.
     * @param key The key of the value to retrieve.
     * @returns The stored string value, or null if the key is not found.
     */
    getItem(key: string): Promise<string | null>;

    /**
     * Removes a securely stored item associated with a key.
     * @param key The key of the item to remove.
     */
    removeItem(key: string): Promise<void>;

    /** Identifies the type of storage strategy used by this instance. */
    getType(): StorageType;
}

/** Interface for handling navigation actions related to authentication flows (OAuth). */
export interface INavigation {
  /**
   * Initiates an external navigation / redirect, typically to an OAuth provider's authorization endpoint.
   * On Web: Navigates the browser window/tab.
   * On RN: Opens a secure browser tab (via AppAuth) or the system browser (via Linking).
   * @param url The authorization endpoint URL to navigate to.
   */
  initiateRedirect(url: string): Promise<void>;

  /**
   * Sets up a listener to capture the incoming redirect URL after successful OAuth authorization.
   * On Web: Checks window.location on load/focus.
   * On RN: Listens for deep links matching the app's configured URI scheme.
   * @param callback The function to call with the captured URL or an error.
   * @returns A function to unsubscribe the listener.
   */
  listenForRedirect(callback: RedirectResultCallback): () => void;
}

/** Interface for retrieving network connectivity information. */
export interface INetworkInfo {
  /**
   * Gets the current network state asynchronously.
   * @returns A promise resolving to the current NetworkState.
   */
  getCurrentState(): Promise<NetworkState>;

  /**
   * Subscribes to changes in the network state.
   * The callback is invoked immediately with the current state and then on any change.
   * @param callback The function to call with the updated NetworkState.
   * @returns A function to unsubscribe the listener.
   */
  subscribe(callback: NetworkChangeCallback): () => void;
}

// --- Platform Manager Interface (/packages/core/src/platform/manager.ts) ---

/** Provides access to platform-specific implementations. Should act as a Singleton. */
export interface IPlatformManager {
  /**
   * Gets the appropriate IStorage implementation.
   * @param storageType The desired storage strategy.
   * @param webKeyProvider REQUIRED function returning the encryption key if storageType is 'secure' on web.
   * @returns An instance conforming to IStorage.
   */
  getStorage(storageType: StorageType, webKeyProvider?: () => Promise<string>): IStorage; // Pass key provider for web secure
  /** Gets the appropriate INavigation implementation for the current platform. */
  getNavigation(): INavigation;
  /** Gets the appropriate INetworkInfo implementation for the current platform. */
  getNetworkInfo(): INetworkInfo;
  /** Returns the detected platform type. */
  getPlatformType(): PlatformType;
}
```

### **6. Tests**
- **Unit Tests:**
    - `PlatformManager`: Verify correct platform detection. Verify correct implementation is returned by `getStorage`/`getNavigation`/`getNetworkInfo`. Test error if web secure storage requested without key provider.
    - `web/storage`: Mock `localStorage`, mock `cryptoUtils`. Test set/get/remove for `memory` and `secure`. Verify encryption/decryption calls. Test quota/permission errors.
    - `web/navigation`: Mock `window.location`. Test `initiateRedirect`. Test `listenForRedirect` parsing various URL forms (query, hash).
    - `web/network`: Mock `navigator.onLine`, `navigator.connection`, `window` events. Test `getCurrentState`, test `subscribe` and callback triggering.
    - `react-native/storage`: Mock `react-native-encrypted-storage`. Test set/get/remove for `secure`. Test `memory` fallback. Test native module errors.
    - `react-native/navigation`: Mock `react-native-app-auth` AND `Linking`. Test `initiateRedirect` calls correct lib. Test `listenForRedirect` sets up listeners or handles `AppAuth` promise. Test parsing results/errors.
    - `react-native/network`: Mock `@react-native-community/netinfo`. Test `getCurrentState`, test `subscribe` and callback triggering. Test mapping of NetInfo types. Test listener cleanup.
    - `cryptoUtils`: Test AES encrypt/decrypt consistency. Test random string generation quality. Test SHA256 implementation.
- **Integration Tests:** (Primarily done in later stages consuming these interfaces)
    - Basic test ensuring `PlatformManager` provides non-null instances for the current test environment.
    - Simulate storing/retrieving data via `AuthManager` which uses `IStorage`.
    - Simulate network status change and verify state update via `INetworkInfo`.

### **7. Integration Checkpoints**
- `PlatformManager` correctly detects platform (Web/RN) in test environments.
- `PlatformManager.getStorage` returns functional `memory` and `secure` implementations for both platforms (web secure requires key).
- `PlatformManager.getNavigation` returns functional redirect/listen implementations for both platforms.
- `PlatformManager.getNetworkInfo` returns functional state query/subscription for both platforms.
- Error propagation from underlying platform APIs (e.g., storage failure, linking error) is handled.

### **8. Documentation Deliverables**
- **Internal:** Comments detailing platform detection logic, specific library usage (`AppAuth` vs `Linking`, `EncryptedStorage`), web encryption implementation (`cryptoUtils`), error handling patterns for platform APIs.
- **External:**
    - **Guides:** Explanation of the abstraction layer's purpose.
    - **RN Setup Guide:** **CRUCIAL** - Detailed steps for installing/linking RN dependencies, configuring `Info.plist`/`AndroidManifest.xml` for deep links (provide examples), required `AppDelegate`/`MainActivity` modifications (provide examples).
    - **Web Storage Guide:** Explain `memory` vs `secure`. **CRUCIAL** - Detail risks of `localStorage`, mandatory nature of `secureStorageEncryptionKey` for web `secure`, developer responsibility for key security.
- **Changelog:** Document platform interfaces, required dependencies/setup changes.

### **9. Considerations & Notes**
- Focus abstractions strictly on kit needs (storage for auth, nav for auth, network for http/polling).
- Prioritize security in `IStorage` implementations (RN native, Web encryption quality + key warning).
- Ensure `INavigation` for RN uses `AppAuth` for better security/UX.
- Handle potential errors from all wrapped platform APIs gracefully.

### **10. Platform-Specific Implementations**
- **Web:**
    - **`IStorage`:** Implement using `memory` (object) and `secure` (localStorage + AES via `cryptoUtils`, requires key). Handle errors.
    - **`INavigation`:** Implement using `window.location` (redirect) and URL parsing (listen).
    - **`INetworkInfo`:** Implement using `navigator.onLine`, events, `navigator.connection`.
- **React Native:**
    - **`IStorage`:** Implement using `memory` and `secure` (via `react-native-encrypted-storage`). Handle native errors.
    - **`INavigation`:** Implement using `react-native-app-auth` (preferred) or `Linking`. Handle native errors/permissions.
    - **`INetworkInfo`:** Implement using `@react-native-community/netinfo`. Handle native errors/cleanup.
