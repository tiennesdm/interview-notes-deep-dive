# React Native — Basic to Advanced Interview Preparation Notes

> **Target Roles:** Mobile Software Engineer (React Native), Senior React Native Engineer, Staff Mobile Architect
> **Difficulty Progression:** `Basic → Intermediate → Advanced → Staff/Architect`
> **Stack Scope:** React Native 0.74–0.77+, New Architecture (JSI, Fabric, TurboModules), Hermes, Yoga, Reanimated 3, FlashList, React Navigation, Native Modules (Swift/Kotlin/C++), Mobile Security & Release Engineering

---

## Table of Contents

1. [Fundamentals (Basic)](#1-fundamentals-basic)
2. [Core Mechanics & Internals (Intermediate)](#2-core-mechanics--internals-intermediate)
3. [Advanced & Production Patterns](#3-advanced--production-patterns)
4. [Architecture Diagram](#4-architecture-diagram)
5. [Top 24 Interview Questions & Deep Answers](#5-top-24-interview-questions--deep-answers)
6. [Common Pitfalls & Anti-Patterns](#6-common-pitfalls--anti-patterns)
7. [2-Minute Quick Revision Cheat Sheet](#7-2-minute-quick-revision-cheat-sheet)

---

## 1. Fundamentals (Basic)

### 1.1 Core Mental Model: React Native vs Web vs Hybrid (WebView)
React Native renders **true native platform views** (`UIView` on iOS, `android.view.View` on Android) driven by JavaScript/TypeScript logic, rather than DOM elements inside a WebView.

| Dimension | React Native | WebView / Ionic / Cordova | Native (Swift / Kotlin) |
| :--- | :--- | :--- | :--- |
| **UI Rendering** | Native views via Yoga layout | HTML/CSS in embedded browser | Native views directly |
| **JS Execution** | Hermes bytecode engine | Browser JS engine (WKWebView) | None (AOT native code) |
| **Animations** | Native/UI thread (Reanimated) | CSS/JS compositor | CoreAnimation / RenderThread |
| **Code Sharing** | 80–95% across iOS/Android | ~95% | 0% (unless KMP/Flutter) |
| **Cold Start** | Fast with Hermes bytecode | Slower (browser init) | Fastest |

### 1.2 Core Components & Platform Primitives
React Native replaces HTML tags with platform-agnostic primitives that compile down to native widgets:
- `View` → `UIView` / `ViewGroup` (layout container; defaults to `display: flex`, `flexDirection: 'column'`)
- `Text` → `UILabel` / `TextView` (**all text must be inside `<Text>`**; raw strings inside `<View>` crash)
- `Image` → `UIImageView` / `ImageView` (explicit `width`/`height` required for remote URIs)
- `Pressable` → preferred over `TouchableOpacity` / `TouchableHighlight` (supports hitSlop, ripple, pressRetentionOffset)
- `TextInput` → `UITextField`/`UITextView` / `EditText`
- `ScrollView` (renders all children immediately) vs `FlatList` / `SectionList` / `FlashList` (virtualized)

```tsx
import React, { useCallback, useState } from 'react';
import {
  StyleSheet,
  Text,
  View,
  Pressable,
  SafeAreaView,
  Platform,
} from 'react-native';

export function CounterCard({ initial = 0 }: { initial?: number }) {
  const [count, setCount] = useState(initial);
  const handlePress = useCallback(() => setCount((c) => c + 1), []);

  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.card}>
        <Text style={styles.title}>Count: {count}</Text>
        <Pressable
          onPress={handlePress}
          hitSlop={12}
          android_ripple={{ color: '#dbeafe' }}
          style={({ pressed }) => [
            styles.button,
            pressed && styles.buttonPressed,
          ]}
          accessibilityRole="button"
          accessibilityLabel={`Increment count, currently ${count}`}
        >
          <Text style={styles.buttonText}>Increment</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, justifyContent: 'center', padding: 16 },
  card: {
    padding: 20,
    borderRadius: 12,
    backgroundColor: '#fff',
    ...Platform.select({
      ios: { shadowColor: '#000', shadowOpacity: 0.1, shadowRadius: 8, shadowOffset: { width: 0, height: 2 } },
      android: { elevation: 4 },
    }),
  },
  title: { fontSize: 20, fontWeight: '600', marginBottom: 12 },
  button: { backgroundColor: '#2563eb', paddingVertical: 12, borderRadius: 8, alignItems: 'center' },
  buttonPressed: { opacity: 0.85 },
  buttonText: { color: '#fff', fontWeight: '600' },
});
```

### 1.3 Flexbox Differences (React Native vs Web CSS)
1. Default `flexDirection` is **`column`** (Web is `row`).
2. `flex` is a **single number** (e.g., `flex: 1`), not a shorthand string. On RN, `flex: 1` means `flexGrow: 1, flexShrink: 1, flexBasis: 0`.
3. Only `display: 'flex'` and `display: 'none'` exist (no `grid`, `block`, or `inline`).
4. No cascading styles (except `<Text>` nested inside `<Text>`).
5. Dimensions are **density-independent pixels (dp/pt)**, unitless numbers (except `'%'` strings).
6. `position: 'relative'` is the default; `absolute` positions relative to parent only (no `fixed`).

### 1.4 Platform-Specific Code
```tsx
// 1. File extensions (resolved at bundle time by Metro)
// Button.ios.tsx / Button.android.tsx / Button.native.tsx

// 2. Platform.select (runtime)
const hitOffset = Platform.select({ ios: 8, android: 12, default: 10 });

// 3. Platform.OS & Platform.Version
if (Platform.OS === 'android' && Platform.Version >= 33) {
  // Request POST_NOTIFICATIONS runtime permission
}
```

### 1.5 Metro Bundler Essentials
Metro is React Native's JS bundler (written in Node.js):
1. **Resolution:** Builds dependency graph honoring `.ios.js`, `.android.js`, `.native.js`.
2. **Transformation:** Transpiles TS/JSX/ESNext via Babel workers in parallel.
3. **Serialization:** Outputs a single JS bundle (or Hermes bytecode `.hbc` in release builds).

---

## 2. Core Mechanics & Internals (Intermediate)

### 2.1 Old Architecture (Bridge) vs New Architecture (JSI + Fabric + TurboModules)

| Feature | Old Architecture (Bridge) | New Architecture (RN 0.76+ Default) |
| :--- | :--- | :--- |
| **JS ↔ Native Comms** | Asynchronous JSON queue over Bridge | **JSI** (C++ HostObjects, direct synchronous calls) |
| **Serialization** | JSON stringify/parse per batch (CPU heavy) | Zero-copy shared C++ memory (`jsi::Value`) |
| **UI Renderer** | Paper (async Shadow Tree, imperative ops) | **Fabric** (C++ Shadow Tree, sync layout, React 18 Concurrent) |
| **Native Modules** | Eagerly initialized at startup | **TurboModules** (lazy-loaded, type-safe via Codegen) |
| **Layout Engine** | Yoga (C++) via Bridge | Yoga (C++) directly inside Fabric |
| **Event Priority** | Single FIFO async queue | Discrete (sync), Continuous (normal), Idle priorities |
| **Cross-Platform Sharing** | Separate Obj-C & Java implementations | Shared **C++ core** (JSI/TurboModules) |

### 2.2 Hermes JavaScript Engine
Hermes is Meta's lightweight AOT-bytecode JS engine optimized for mobile:
- **Build-time bytecode compilation:** `.js` → `.hbc` during release build; eliminates runtime parsing/compilation.
- **Improved TTI (Time to Interactive):** Significantly faster cold start compared to JSC/V8 on mid-tier Android.
- **Hades Garbage Collector:** Concurrent, generational mark-sweep GC running mostly on a background thread to reduce UI jank pauses.
- **Smaller binary & lower RAM:** No JIT compiler shipped (JIT is also restricted by iOS security policies).

### 2.3 Threading Model in React Native
1. **UI / Main Thread (Native):** Renders native views, handles touch events, runs CoreAnimation / Android Choreographer. Must stay within **16.67ms/frame (60fps)** or **8.33ms/frame (120fps ProMotion)**.
2. **JS Thread:** Executes React reconciliation, business logic, API parsing, state updates. Blocking this freezes JS-driven UI updates and touch handlers.
3. **Shadow / Layout Thread (Yoga):** Computes Flexbox layout into absolute `x, y, width, height` coordinates. In Fabric, layout can also happen synchronously on the UI thread for urgent updates.
4. **Native Modules Thread(s):** Background threads where TurboModules / async native work (storage, crypto, camera) run.

### 2.4 Yoga Layout Engine
- Open-source C++ implementation of CSS Flexbox.
- Converts virtual RN layout nodes into native frame coordinates (`CGRect` on iOS, `LayoutParams` on Android).
- **View Flattening (Android/Fabric):** Fabric collapses layout-only `<View>` wrappers (no background, border, or events) so the native view hierarchy stays shallow, saving memory and measure/layout passes.

### 2.5 Codegen & Type-Safe Native Specs
Codegen parses TypeScript specs (`Native*.ts` / `*NativeComponent.ts`) at build time and emits C++/Obj-C++/Java/Kotlin boilerplate that guarantees type safety between JS and native.

```ts
// specs/NativeBiometricAuth.ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  isAvailable(): boolean; // Synchronous via JSI!
  authenticate(reason: string): Promise<boolean>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('BiometricAuth');
```

### 2.6 Memory Management & Bridge/JSI Leaks
- Holding closures over large native image buffers or navigation screens causes retained objects.
- Uncleaned `DeviceEventEmitter` / `NativeEventEmitter` listeners, `setInterval`, or `AppState` listeners leak entire component trees.
- **Fix:** Always return cleanup functions from `useEffect`, abort in-flight `fetch` requests with `AbortController`, and cancel pending Reanimated animations with `cancelAnimation(sharedValue)` on unmount.

---

## 3. Advanced & Production Patterns

### 3.1 Reanimated 3 & Worklets (60/120fps UI-Thread Animations)
Traditional `Animated` API sends animation configs over the Bridge (or uses `useNativeDriver: true` limited to `transform`/`opacity`). **Reanimated 3** serializes JS functions tagged with `'worklet'` and executes them in a **secondary Hermes/JSI runtime directly on the UI thread**.

```tsx
import Animated, {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
  interpolate,
  Extrapolation,
} from 'react-native-reanimated';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';

export function SwipeableCard() {
  const translateX = useSharedValue(0);

  const pan = Gesture.Pan()
    .onUpdate((e) => {
      'worklet'; // Runs on UI thread — zero JS thread blocking
      translateX.value = e.translationX;
    })
    .onEnd(() => {
      'worklet';
      translateX.value = withSpring(0, { damping: 15, stiffness: 150 });
    });

  const animatedStyle = useAnimatedStyle(() => {
    const rotate = interpolate(
      translateX.value,
      [-200, 0, 200],
      [-12, 0, 12],
      Extrapolation.CLAMP
    );
    return {
      transform: [{ translateX: translateX.value }, { rotate: `${rotate}deg` }],
    };
  });

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={[styles.card, animatedStyle]} />
    </GestureDetector>
  );
}
```
> **Rule:** Never mutate React `useState` inside a worklet. Use `runOnJS(fn)(args)` only when transitioning back to JS (e.g., on gesture end to trigger an API call).

### 3.2 List Virtualization: FlatList vs FlashList (Shopify)
| Feature | `FlatList` | `FlashList` |
| :--- | :--- | :--- |
| **Mechanism** | Virtualization (unmounts off-screen views, creates new ones) | **Cell recycling** (reuses existing native views, like `RecyclerView`/`UICollectionView`) |
| **Blank space on fast scroll** | Common when JS thread lags | Eliminated via recycling + `estimatedItemSize` |
| **Required tuning** | `keyExtractor`, `getItemLayout`, `windowSize`, `maxToRenderPerBatch`, `removeClippedSubviews` | `estimatedItemSize`, `getItemType` (for heterogeneous rows) |
| **Performance caveat** | Heavy unmount/remount GC churn | Never put local `useState` keyed off old row data without resetting on item change |

```tsx
<FlashList
  data={listings}
  renderItem={renderListing}
  keyExtractor={(item) => item.id}
  estimatedItemSize={120}
  getItemType={(item) => item.kind} // Separate recycling pools per layout type
  onEndReached={loadNextPage}
  onEndReachedThreshold={0.4}
/>
```

### 3.3 Navigation Architecture (React Navigation / Expo Router)
- Prefer **`@react-navigation/native-stack`** (backed by `UINavigationController` / Android `Fragment`) over JS-based stack navigator for native transitions, memory efficiency, and smooth back gestures.
- **Avoid passing large objects or functions** in navigation params (breaks deep linking & state persistence). Pass `id` and read entity from TanStack Query / Zustand / SQLite cache.
- **Screen Lifecycle:** Components in a stack remain **mounted** when pushed over. Use `useFocusEffect` instead of `useEffect` for screen-focus refreshes or hardware back button listeners.

### 3.4 Offline-First Architecture & Local Storage
| Storage Layer | Engine | Best Use Case | Speed |
| :--- | :--- | :--- | :--- |
| **AsyncStorage** | Unencrypted SQLite/files (async Bridge) | Legacy small prefs only | Slow |
| **MMKV** | C++ memory-mapped key-value via JSI | Auth tokens (encrypted mode), flags, Zustand persist | **~30× faster than AsyncStorage** |
| **WatermelonDB / op-sqlite** | SQLite + lazy observables / JSI | Large relational datasets, offline sync | Very fast |
| **Keychain / Keystore** | iOS Secure Enclave / Android Hardware Keystore | Passwords, refresh tokens, encryption keys | Fast & secure |

**Offline Mutation Queue Pattern:**
1. Generate client UUID (`idempotencyKey`) for every write.
2. Optimistically update local DB/UI immediately (`pending` status).
3. Enqueue mutation in persistent SQLite/MMKV outbox table.
4. Flush queue on `NetInfo` reconnect using exponential backoff + jitter.
5. Reconcile server response (last-write-wins, server-authoritative timestamps, or field-level merge / CRDT for collaborative fields).

### 3.5 Deep Linking & Universal Links / App Links
- **Custom Scheme (`myapp://property/42`):** Simple, but can be hijacked by another app; fails gracefully? No, shows error if app isn't installed.
- **Universal Links (iOS) / App Links (Android):** Verified HTTPS links (`https://example.com/property/42`).
  - iOS: Host `/.well-known/apple-app-site-association` (no `.json` extension, `application/json`, HTTPS, no redirects) + Associated Domains entitlement.
  - Android: Host `/.well-known/assetlinks.json` with SHA-256 signing cert fingerprint + `android:autoVerify="true"` in `AndroidManifest.xml`.
- **Cold-start vs Warm-start:** Always handle `Linking.getInitialURL()` (cold start) AND `Linking.addEventListener('url', ...)` (warm start), gating navigation until auth/navigation container is ready.

### 3.6 OTA Updates (EAS Update / CodePush Alternatives)
- **Allowed:** JS bundle changes, Hermes bytecode updates, bundled images/assets.
- **NOT Allowed (requires Store binary release):** Native code edits (Swift/Kotlin/C++), new native dependencies, `Info.plist`/`AndroidManifest.xml` changes, permission changes, RN version upgrades.
- **Production Safety:** Mandatory **code signing** for OTA bundles, staged rollouts (1% → 10% → 50% → 100%), automatic rollback on crash-on-launch (error boundary / native watchdog).
- **App Store Compliance:** Do not materially alter the app's primary purpose or introduce disallowed payment flows via OTA (Apple Guideline 3.3.2).

### 3.7 Release Engineering (App Store & Play Store)
- **Android:** Release build as `.aab` (Android App Bundle), signed with **Upload Key** (Play App Signing holds the release key). Enable **R8/ProGuard** shrinking & obfuscation (keep rules for JNI/Hermes/reflection libraries). Check 16KB page size alignment (Android 15+).
- **iOS:** Signed via Provisioning Profile + Distribution Certificate (managed cleanly with **Fastlane Match** in a private encrypted git repo). Upload `.ipa` to TestFlight; include **dSYMs** for Crashlytics/Sentry symbolication.
- **Observability:** Source maps uploaded to Sentry per `release` + `dist` (version + buildNumber). Track cold/warm TTI, JS FPS, UI FPS, ANR rate (<0.47% Play Vitals threshold), and crash-free sessions (>99.5%).

### 3.8 Mobile Security Checklist
1. **Never store secrets/API keys in JS bundle** (trivially extracted from `.ipa`/`.apk` via `strings` or Hermes decompiler). Proxy sensitive calls via your backend.
2. **Secure token storage:** `react-native-keychain` (`ACCESSIBLE.WHEN_UNLOCKED_THIS_DEVICE_ONLY`) or encrypted MMKV with key derived from Keychain/Keystore.
3. **SSL/TLS Certificate Pinning:** Pin **public key (SPKI) hash**, not leaf certificate, and always include a **backup pin** so cert rotation doesn't brick old app versions.
4. **Jailbreak / Root / Debugger detection:** Defense-in-depth for fintech/banking apps; pair with server-side attestation (**Apple App Attest** / **Google Play Integrity API**).
5. **Sensitive Screen Protection:** Blur app switcher snapshot on background (`AppState`) and block screenshots (`FLAG_SECURE` on Android) for PII/banking screens.
6. **Input & WebView Hardening:** Disable `javaScriptEnabled` when not needed, restrict `originWhitelist`, validate deep link params strictly (prevent open redirect / path traversal).

### 3.9 Performance Debugging Toolkit
- **React DevTools Profiler:** Find wasted re-renders & expensive commit phases.
- **Perf Monitor / Flipper / Rozenite / React Native DevTools:** Inspect JS FPS vs UI FPS simultaneously.
- **Xcode Instruments (Time Profiler, Allocations, Leaks)** & **Android Studio Profiler (CPU, Memory, Perfetto):** Diagnose native thread stalls, image OOMs, and leaked `UIView`/`Bitmap` allocations.
- **Bundle Visualization:** `react-native-bundle-visualizer` or `source-map-explorer` to catch accidental heavy imports (e.g., full `lodash` or `moment` locales).

---

## 4. Architecture Diagram

```mermaid
flowchart TB
    subgraph JS["JS / Hermes Thread"]
        React["React 18/19 Tree & Hooks"]
        Reconciler["React Fiber Reconciler"]
        JSRuntime["Hermes Bytecode Engine (.hbc)"]
    end

    subgraph JSI["JSI (C++ Zero-Copy Layer)"]
        HostObj["jsi::HostObject & Shared C++ Memory"]
    end

    subgraph NewArch["New Architecture Core (C++)"]
        Fabric["Fabric Renderer + Shadow Tree"]
        Yoga["Yoga Flexbox Engine"]
        Turbo["TurboModules (Lazy + Codegen)"]
    end

    subgraph Native["Native Platform Threads"]
        UI["UI / Main Thread\n(UIView / Android View + Reanimated Worklets)"]
        BG["Background / Module Threads\n(MMKV, SQLite, Camera, Biometrics)"]
    end

    React --> Reconciler --> JSRuntime
    JSRuntime <-->|"Direct Sync / Async Calls"| HostObj
    HostObj <--> Fabric
    HostObj <--> Turbo
    Fabric <--> Yoga
    Fabric -->|"Mount C++ Diffs"| UI
    Turbo --> BG
    UI -.->|"High-Priority Gestures / Events"| HostObj
```

---

## 5. Top 24 Interview Questions & Deep Answers

### Basic (1–6)
1. **What is the difference between `ScrollView` and `FlatList`?**
   `ScrollView` renders and mounts all child elements simultaneously, consuming memory proportional to total items — fine for small forms (<30 items). `FlatList` virtualizes rows using a sliding window (`windowSize`, default 21 viewports), unmounting far off-screen items to keep memory bounded for large datasets.
2. **Why does React Native require all text to be wrapped inside `<Text>`?**
   Native platforms do not have generic text nodes inside layout containers (`UIView`/`ViewGroup`). `<Text>` maps to `UILabel`/`TextView` and handles font measurement, line wrapping, and accessibility attributes.
3. **Explain `StyleSheet.create` vs inline style objects.**
   Historically `StyleSheet.create` registered styles once by numeric ID across the Bridge. On the New Architecture, it still provides static validation (type checking, typo detection), object freezing in dev mode, and avoids allocating fresh style objects on every render (which helps `React.memo` shallow comparisons).
4. **What is the difference between `flex: 1` on Web vs React Native?**
   On Web, `flex: 1` expands to `1 1 0%`. In RN (Yoga), `flex` only accepts a number: `flex: 1` sets `flexGrow: 1, flexShrink: 1, flexBasis: 0` (ignores content intrinsic size). Also default `flexDirection` is `column`.
5. **What is Metro and how does it differ from Webpack?**
   Metro is a bundler specifically tuned for React Native: fast incremental rebuilds, parallel Babel transformation, platform file extensions (`.ios.js`/`.android.js`), and inline requires support. Unlike Webpack, it does not target arbitrary web plugin ecosystems or code-split chunks in the browser sense by default.
6. **When would you use `Pressable` over `TouchableOpacity`?**
   `Pressable` is the modern core primitive supporting state-based styling callbacks (`({ pressed }) => ...`), `hitSlop`, `pressRetentionOffset`, `android_ripple`, and future-proof accessibility interactions.

### Intermediate (7–12)
7. **Explain how the Old Bridge worked and why it was a bottleneck.**
   The Bridge passed asynchronous, batched JSON-serialized messages between JS and Native threads. High-frequency events (e.g., scrolling at 60fps, drag gestures) caused serialization overhead, thread hopping, async lag (blank white areas during fast scroll), and made synchronous layout measurement impossible.
8. **How does JSI solve the Bridge bottleneck?**
   JSI (JavaScript Interface) is a lightweight C++ layer allowing JS to hold direct references to C++ `HostObject`s and invoke methods synchronously without JSON serialization. It also decouples RN from a specific JS engine (Hermes, JSC, V8).
9. **What is Fabric and how does it enable React 18 Concurrent Features?**
   Fabric is the new C++ rendering system. It shares an immutable Shadow Tree between JS and UI threads, supports synchronous layout/mounting for urgent events (text input, gestures), and integrates with React Fiber priority lanes (`startTransition`, `useDeferredValue`).
10. **What are TurboModules and Codegen?**
    TurboModules are lazily initialized native modules exposed via JSI (instead of loading every native module at app launch). Codegen statically parses TypeScript spec files to generate type-safe C++/Obj-C++/Java bindings at build time.
11. **Why is Hermes faster than JSC for mobile cold start?**
    Hermes compiles JS to compact bytecode (`.hbc`) at build time, skipping parse/compile on startup, uses memory-efficient bytecode structures, and runs a concurrent GC (Hades) off the main thread.
12. **What is View Flattening and why does it matter?**
    Nested `<View>` containers used purely for Flexbox alignment bloat native view trees and slow down measure/layout passes. Fabric automatically flattens layout-only views into their children's coordinates so fewer native `UIView`/`View` objects are instantiated.

### Advanced (13–18)
13. **How do Reanimated worklets avoid blocking the JS thread?**
    The Reanimated Babel plugin marks functions containing `'worklet'` and captures their serialized AST/closures. At runtime, Reanimated runs a dedicated lightweight JSI/Hermes runtime on the UI thread, evaluating gesture and animation math every display refresh frame (VSync) without waiting for the main JS thread.
14. **Why is `FlashList` faster than `FlatList` for complex feeds?**
    `FlatList` destroys and recreates native views as items scroll out of and into the window, triggering React reconciliation + GC churn. `FlashList` recycles off-screen native view containers (mirroring `RecyclerView`/`UICollectionView`) and merely swaps their data bindings using `getItemType` pools.
15. **How do you debug a situation where UI FPS is 60 but JS FPS drops to 12?**
    That indicates the native UI thread (gestures/Reanimated/scroll) is smooth, while the JS thread is saturated — typically by expensive React re-renders, unmemoized Context updates, heavy synchronous JSON parsing, `console.log` spam, or un-debounced scroll listeners. Profile with React DevTools Profiler and Hermes CPU flamegraph (Sampling Profiler).
16. **How do you prevent blank white flashes on `FlatList` or navigation transitions?**
    For `FlatList`: migrate to `FlashList`, provide accurate `estimatedItemSize`, use lightweight placeholder skeletons, and optimize image decoding (`expo-image` / `FastImage` with downsampling). For navigation: use `@react-navigation/native-stack` and defer heavy data fetches using `InteractionManager.runAfterInteractions` (or render cached data first).
17. **Explain SSL/TLS pinning best practices so you never brick production users.**
    Pin the **Subject Public Key Info (SPKI) SHA-256 hash** (not the leaf cert), include at least **one backup pin** for an upcoming rotation key, define a pin expiration date with safe fallback or remote-config emergency update window, and automate CI alerts 30 days before cert rotation.
18. **How do Universal Links (iOS) and App Links (Android) prevent hijacking compared to custom URI schemes?**
    Custom schemes (`myapp://`) have no ownership verification — any malicious app can register the same scheme. Universal/App Links require cryptographic domain verification via HTTPS-hosted `apple-app-site-association` and `assetlinks.json` files fetched by the OS at install time.

### Real-World Scenario / Debugging (19–24)
19. **Your app crashes with OOM only on low-RAM Android devices when browsing a photo gallery. Root cause & fix?**
    *Root cause:* Full-resolution camera images (4000×3000 px × 4 bytes = **48MB uncompressed bitmap each**) decoded directly into heap/ashmem, plus `ScrollView` or unrecycled `FlatList` keeping multiple bitmaps alive.
    *Fix:* Downsample images on server/CDN (`?w=400&format=webp`), use `expo-image` with disk/memory cache limits and `recyclingKey`, use `FlashList`, and release caches on `memoryWarning`.
20. **A release build crashes immediately on launch on Android, while Debug works fine. How do you investigate?**
    Usually **R8/ProGuard** stripping reflection-referenced classes, missing native `.so` ABI, or a JS error hidden by dev tools. Check `adb logcat -b crash`, disable R8 temporarily to isolate, inspect `mapping.txt` to retrace stack traces, and add `-keep` rules for affected packages.
21. **How would you architect an offline-first field inspection app with 50,000 records and photo uploads?**
    Use SQLite (`op-sqlite` or WatermelonDB) with indexed tables for fast local queries, MMKV for lightweight sync cursors/tokens, an outbox mutation queue with `idempotencyKey`, chunked/resumable background photo uploads (WorkManager on Android / `URLSession` background config on iOS), and conflict resolution via version vectors or field-level timestamps.
22. **You ship a bad JS bundle via OTA update that crashes 100% of users on launch before JS finishes loading. How do you recover?**
    An OTA SDK with **native launch-health verification** (e.g., EAS Update / custom flag) detects that the app never reached the `markUpdateHealthy()` call within N seconds or crashed twice consecutively, automatically reverts to the last known good bundle or embedded binary bundle on the next cold start.
23. **Users report 4–5 second cold start time on Android release builds. How do you cut it under 1.5s?**
    Verify Hermes bytecode (`.hbc`) is enabled, enable `inlineRequires: true` in `metro.config.js`, audit top-level imports with bundle visualizer, convert eager native modules to lazy TurboModules, defer non-critical SDK init (analytics, push permissions, feature flags) until after first frame, and configure Baseline Profiles on Android.
24. **How do you safely handle JWT refresh tokens when 5 API requests return `401 Unauthorized` simultaneously?**
    Implement a **single-flight refresh mutex**: the first `401` triggers one `POST /auth/refresh` promise stored in a module-level variable; the other 4 requests await that same promise, then retry once with the new access token. If refresh fails, clear Keychain atomically and route to login.

---

## 6. Common Pitfalls & Anti-Patterns

### 6.1 Inline Functions & Object Props Breaking `React.memo`
```tsx
// BAD: New object & closure created every render, defeating React.memo
<FlatList
  data={items}
  renderItem={({ item }) => (
    <Row item={item} style={{ padding: 12 }} onPress={() => select(item.id)} />
  )}
/>

// GOOD: Stable callbacks, StyleSheet reference, memoized Row
const renderItem = useCallback(
  ({ item }: { item: Item }) => <MemoRow item={item} onSelect={handleSelect} />,
  [handleSelect]
);
```

### 6.2 Animating Layout Properties or Driving Gestures via `useState`
```tsx
// BAD: Triggers React reconciliation on every finger-move pixel (janky 15fps)
const [x, setX] = useState(0);
onPanMove((dx) => setX(dx));

// GOOD: Reanimated SharedValue on UI thread (silky 60/120fps)
const x = useSharedValue(0);
onPanUpdate((e) => { 'worklet'; x.value = e.translationX; });
```

### 6.3 Storing Sensitive Tokens in `AsyncStorage`
```tsx
// BAD: Plaintext unencrypted SQLite file readable on rooted/backed-up devices
await AsyncStorage.setItem('refresh_token', token);

// GOOD: Hardware-backed Keychain / Keystore
import * as Keychain from 'react-native-keychain';
await Keychain.setGenericPassword('session', token, {
  accessible: Keychain.ACCESSIBLE.WHEN_UNLOCKED_THIS_DEVICE_ONLY,
});
```

### 6.4 Passing Non-Serializable Functions / Objects in Navigation Params
```tsx
// BAD: Breaks deep links, state persistence, and emits warnings
navigation.navigate('Detail', { item: hugeObject, onSave: () => refetch() });

// GOOD: Pass primitive IDs only
navigation.navigate('Detail', { itemId: hugeObject.id });
```

### 6.5 Forgetting `AbortController` / Cleanup in `useEffect`
- Always cancel in-flight fetches, timers, and `EventEmitter` subscriptions to prevent state updates on unmounted screens and memory leaks.

---

## 7. 2-Minute Quick Revision Cheat Sheet

- **RN Rendering:** Native views (`UIView` / `View`), Flexbox via **Yoga** (default `column`, `flex: 1` = grow 1, shrink 1, basis 0).
- **New Architecture (default 0.76+):**
  - **JSI:** C++ HostObject layer (zero-copy, synchronous, engine-agnostic).
  - **Fabric:** C++ Shadow Tree renderer (Concurrent React, sync layout, view flattening).
  - **TurboModules:** Lazy-loaded, Codegen type-safe native modules.
  - **Hermes:** AOT bytecode (`.hbc`) + Hades concurrent GC → fast TTI, low RAM.
- **Threads:** UI/Main (16.6ms @ 60Hz, 8.3ms @ 120Hz) | JS (Hermes) | Shadow (Yoga) | Native Module BG threads.
- **Animations:** Reanimated 3 `'worklet'` executes on UI thread; never call `setState` inside worklet (use `runOnJS` sparingly).
- **Lists:** Prefer **FlashList** (cell recycling + `estimatedItemSize` + `getItemType`) over `FlatList` for complex feeds.
- **Storage:** **Keychain/Keystore** (tokens) | **MMKV** (fast JSI KV) | **SQLite/WatermelonDB** (relational offline-first).
- **Links:** Universal Links (`apple-app-site-association`) & App Links (`assetlinks.json`, `autoVerify="true"`).
- **OTA vs Store:** JS/assets only via OTA (signed + rollback watchdog); native code/permissions require binary release.
- **Security:** No secrets in JS bundle, SPKI cert pinning + backup pin, App Attest / Play Integrity, `FLAG_SECURE`.
- **Android ANR threshold:** <0.47% | **Crash-free sessions target:** >99.5% | **Cold start:** `inlineRequires`, Hermes, lazy TurboModules.


---

## Deep Dive Part A: Engine & New Architecture Internals

### A.1 Old Bridge Bottleneck vs JSI (`HostObject` / `HostFunction`) Internals

#### Why the Legacy Bridge Failed at High Frequency
```text
Old Architecture (Legacy Bridge):
JS Thread (Hermes/JSC)
   │ 1. Pack call into JSON array: [moduleId, methodId, params]
   │ 2. JSON.stringify()  (CPU + heap alloc)
   ▼
═══ Asynchronous MessageQueue (batched every ~5ms) ═══
   │ 3. JSON.parse() on Native/Shadow thread
   │ 4. Reflection lookup & invoke ObjC/Java method
   ▼
Native Module / UIManager
```
- **Fundamental limitations:**
  1. **No synchronous calls:** Reading screen dimensions, scroll offset, or MMKV keys required callbacks/Promises across frames → layout flicker (white flashes) and impossible 60/120fps gestures.
  2. **Double serialization cost:** Every huge base64 image, GPS array, or view hierarchy prop got serialized to JSON string, copied across thread boundaries, and parsed back.
  3. **Queue congestion:** One chatty analytics or scroll listener could starve UI updates in the same batched queue.

#### JSI (JavaScript Interface) — C++ Foundation
**JSI** is a lightweight, engine-agnostic **C++ abstract layer** (`facebook::jsi::Runtime`) that wraps Hermes, JSC, or V8. It allows JavaScript to hold a **direct pointer (`std::shared_ptr<jsi::HostObject>`)** to a C++ object and call native methods **synchronously with zero serialization**.
```cpp
// Conceptual C++ JSI HostFunction registered directly on globalThis
jsi::Function fastAdd = jsi::Function::createFromHostFunction(
    runtime,
    jsi::PropNameID::forAscii(runtime, "fastHash"),
    1,
    [](jsi::Runtime& rt, const jsi::Value&, const jsi::Value* args, size_t count) -> jsi::Value {
        std::string input = args[0].asString(rt).utf8(rt);
        double hash = computeCrc32(input); // Executes synchronously in C++!
        return jsi::Value(hash);
    }
);
runtime.global().setProperty(runtime, "fastHash", std::move(fastAdd));
```
- **`jsi::HostObject`:** Exposes C++ properties/methods via `get(rt, propName)` / `set(rt, propName, value)` hooks — powers **MMKV**, **VisionCamera**, **Skia**, **Reanimated**, **SQLite-JSI**.
- **`jsi::ArrayBuffer` (Zero-Copy Shared Memory):** JS `Uint8Array` and C++ camera/audio processors read the **exact same physical RAM buffer** — zero JSON/Base64 copies!
- **Thread safety rule:** A `jsi::Runtime` is **NOT thread-safe**. Never touch it from a background thread directly; marshal back using `CallInvoker::invokeAsync` (JS thread) or Reanimated's UI-thread runtime.

---

### A.2 Fabric Renderer: C++ Shadow Tree, Yoga Layout & Mounting Pipeline

Fabric replaces the old async `UIManager` with a **C++ immutable Shadow Tree** shared cleanly between JS and Native threads, unlocking **React 18+ Concurrent Features** (`useTransition`, `Suspense`, synchronous `measureLayout`).

```text
Step 1: Render Phase (JS Thread or BG)
   React Element Tree ──► Fabric creates immutable ShadowNode tree in C++

Step 2: Commit Phase (C++ / Yoga)
   Shadow Tree committed atomically:
   ├── Clone dirty path (structural sharing — unchanged subtrees reused!)
   ├── Run Yoga Flexbox layout calculation (width/height/x/y/padding/border)
   └── View Flattening: collapse layout-only <View> nodes (huge perf win!)

Step 3: Mount Phase (UI / Main Thread)
   Diff old committed tree vs new committed tree → minimal MutationInstructions:
   CREATE | DELETE | INSERT | REMOVE | UPDATE (applied synchronously on Main Thread)
```
- **Why View Flattening matters:** Deeply nested `<View>` wrappers with only `flexDirection`/`padding` (no background, border, shadow, opacity, or accessibility label) are **dropped from the native Android `ViewGroup` / iOS `UIView` hierarchy** during Commit, slashing native view count by 40–60% and cutting Android `measure/layout` depth!
- **Event Priority Mapping:** Fabric lets UI-thread events (scroll, tap, text input) invoke **synchronous discrete commits** (`EventPriority::Sync`), preventing the classic "button tap ignored during heavy JS list render" problem.
- **Synchronous Layout Reading (`useLayoutEffect`):** Because the Shadow Tree lives in C++, JS can measure a component synchronously *before* the browser/OS paints the frame — zero tooltip/popover jump!

---

### A.3 TurboModules & Codegen Spec Pipeline

- **Lazy Loading:** In the old architecture, **every** native module initialized at app launch even if the user never opened the Camera or Maps screen. TurboModules initialize **strictly on first JS access** (`TurboModuleRegistry.getEnforcing<Spec>('MyModule')`), dramatically cutting cold-start time.
- **Codegen (Single Source of Truth):** You write a strict TypeScript/Flow spec (`NativeCrypto.ts`). At build time, `react-native-codegen` parses it and generates:
  - **C++ JSI binding boilerplate** (type checks + marshaling)
  - **Android Kotlin/Java abstract spec** (`NativeCryptoSpec.java`)
  - **iOS Objective-C++ protocol** (`NativeCryptoSpec.h`)
- Any type mismatch between JS and Native becomes a **compile-time build error** instead of a runtime production crash!

```typescript
// specs/NativeDeviceCrypto.ts — Codegen TurboModule spec
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  getHardwareId(): string; // synchronous JSI call!
  encryptPayload(plaintext: string, keyAlias: string): Promise<string>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('DeviceCrypto');
```

---

### A.4 Hermes Engine Internals: AOT Bytecode, Hades GC & Memory Profiling

| Phase | JSC / V8 (JIT) | Hermes (AOT Bytecode `.hbc`) |
| :--- | :--- | :--- |
| **Build time** | Bundles raw JS text | Compiles JS → optimized **binary bytecode (`.hbc`)** via `hermesc` |
| **Cold start** | Must parse, lex, compile JS → bytecode on user's phone | `mmap()`s `.hbc` straight into memory — **zero parse/compile cost**! |
| **Peak CPU loops** | Slightly faster (JIT optimizes hot loops) | Slightly slower (interpreter only), irrelevant for UI-driven mobile apps |
| **Garbage Collector** | Stop-the-world pauses | **Hades** — concurrent generational mark-and-sweep GC (runs mostly on BG thread → <1ms pause!) |
| **Memory footprint** | Higher (JIT compiler RAM + code cache) | **30–50% lower RAM** on low-end Android (crucial for 2–4 GB devices!) |

- **Hades GC Generations:**
  - **Young Generation (YG):** Fixed-size bump-pointer nursery (short-lived objects die fast). Minor GC is ultra-fast.
  - **Old Generation (OG):** Surviving objects promoted here. Hades marks concurrently on a background thread so UI/JS stays responsive.
- **Debugging Memory Leaks in Hermes:** Connect Chrome DevTools via `hermes-inspector` / RN DevTools → take **Heap Snapshot #1** → push & pop target screen 10× → force GC → take **Heap Snapshot #2** → filter by **Retained Size delta** and inspect **Retainers** (closures, global singletons, unremoved `DeviceEventEmitter` listeners, timers).

---

### A.5 Reanimated 3 Worklets & Gesture Handler Composition

- **Worklet Mechanics:** Reanimated spins up a **secondary Hermes JS runtime directly on the UI Thread**. Any function marked `'worklet'` (or passed to `useAnimatedStyle`, `useAnimatedScrollHandler`, Gesture Handler callbacks) is transformed by the **Reanimated Babel Plugin** into a serializable closure shipped once to the UI runtime.
- **Zero JS-thread round-trips:** While the JS thread is busy fetching JSON or reconciling React trees, **pan/pinch/scroll gestures still execute at 120Hz (8.3ms frame budget)** on the UI thread!
- **Critical Gotcha — Calling JS from Worklet:** Never call `setState`, `console.log` heavy objects, or Axios directly inside a worklet. Use `runOnJS(fn)(primitiveArg)` *only* on discrete events (e.g., `onEnd`), never inside `onUpdate`.
- **Gesture Composition (RNGH v2):**
  ```tsx
  const pan = Gesture.Pan().onUpdate((e) => { 'worklet'; x.value = e.translationX; });
  const pinch = Gesture.Pinch().onUpdate((e) => { 'worklet'; scale.value = e.scale; });
  const composed = Gesture.Simultaneous(pan, pinch); // vs Exclusive / Race
  ```
  - `Simultaneous`: map pan + pinch zoom together.
  - `Race`: swipe-to-dismiss vs vertical scroll (first recognizer to pass threshold wins).
  - `Exclusive`: double-tap vs single-tap (single waits for double to fail).

---

### A.6 Build Pipelines, ProGuard/R8, CocoaPods & Crash Symbolication

#### Android Release Pipeline
- `JS Bundle + Assets` → `hermesc` produces `index.android.bundle` (bytecode) + `index.android.bundle.map` (composed sourcemap: **Metro map + Hermes map**!).
- **Gradle + R8 (replaces ProGuard):** Shrinks unused bytecode classes, obfuscates identifiers, optimizes bytecode. **Classic Crash:** R8 strips reflection-invoked native module classes or Gson/Moshi DTO fields → always verify release APK with `minifyEnabled true` and add `-keep` rules in `proguard-rules.pro`.
- **Outputs:** `.aab` (Android App Bundle for Play Store dynamic ABI/density splits), **`mapping.txt`** (R8 deobfuscation), native C++ **`.so` debug symbols**.

#### iOS Release Pipeline
- **CocoaPods / SPM:** Links React Native C++ pods + native SDKs; `use_frameworks! :linkage => :static` often required for Firebase/Swift pods; always commit `Podfile.lock`.
- **Xcode Archive (`xcodebuild`):** Compiles Swift/ObjC/C++ → embeds Hermes `.hbc` bundle → codesigns with Distribution Certificate + Provisioning Profile → emits `.ipa` + **`.dSYM`** (DWARF debug symbols for native crashes).

#### 3-Layer Crash Symbolication Matrix
| Crash Layer | Artifact Required to Deobfuscate | Uploaded To |
| :--- | :--- | :--- |
| **JS / Hermes Stack Trace** | Composed `index.*.bundle.map` (Hermes bytecode offsets → TS lines!) | Sentry / Crashlytics / Bugsnag |
| **Android Java / Kotlin** | R8 `mapping.txt` | Play Console / Crashlytics / Sentry |
| **Android Native C++ / JSI** | Unstripped `.so` debug symbols (`ndk-symbolizer`) | Play Console / Sentry |
| **iOS ObjC / Swift / C++** | `.dSYM` bundle (exact UUID match with `.ipa`!) | Crashlytics / Sentry / Xcode Organizer |

---

## Deep Dive Part B: Complete Production Code Blueprints

### B.1 Hardware-Backed Token Storage + Single-Flight Silent Refresh (Axios Interceptor)
```typescript
import axios, { type AxiosError, type InternalAxiosRequestConfig } from 'axios';
import * as Keychain from 'react-native-keychain';

const SERVICE_NAME = 'com.app.auth.tokens';

export async function saveTokens(accessToken: string, refreshToken: string) {
  await Keychain.setGenericPassword('session', JSON.stringify({ accessToken, refreshToken }), {
    service: SERVICE_NAME,
    accessible: Keychain.ACCESSIBLE.AFTER_FIRST_UNLOCK_THIS_DEVICE_ONLY,
    // Optional for high-security fintech actions: accessControl: Keychain.ACCESS_CONTROL.BIOMETRY_CURRENT_SET
  });
}

export async function readTokens(): Promise<{ accessToken: string; refreshToken: string } | null> {
  const creds = await Keychain.getGenericPassword({ service: SERVICE_NAME });
  if (!creds) return null;
  try {
    return JSON.parse(creds.password);
  } catch {
    await Keychain.resetGenericPassword({ service: SERVICE_NAME });
    return null;
  }
}

export const api = axios.create({ baseURL: 'https://api.example.com', timeout: 10000 });

let refreshPromise: Promise<string | null> | null = null;

async function performSingleFlightRefresh(): Promise<string | null> {
  if (!refreshPromise) {
    refreshPromise = (async () => {
      const tokens = await readTokens();
      if (!tokens?.refreshToken) return null;
      try {
        // Use bare axios (NOT `api`) to prevent infinite 401 interceptor loops!
        const { data } = await axios.post('https://api.example.com/v1/auth/refresh', {
          refreshToken: tokens.refreshToken,
        }, { timeout: 8000 });
        await saveTokens(data.accessToken, data.refreshToken); // rotate refresh token
        return data.accessToken as string;
      } catch {
        await Keychain.resetGenericPassword({ service: SERVICE_NAME });
        return null;
      } finally {
        refreshPromise = null;
      }
    })();
  }
  return refreshPromise;
}

api.interceptors.request.use(async (config) => {
  const tokens = await readTokens();
  if (tokens?.accessToken) config.headers.Authorization = `Bearer ${tokens.accessToken}`;
  return config;
});

api.interceptors.response.use(
  (res) => res,
  async (error: AxiosError) => {
    const original = error.config as InternalAxiosRequestConfig & { _retried?: boolean };
    if (error.response?.status === 401 && original && !original._retried) {
      original._retried = true;
      const newAccess = await performSingleFlightRefresh();
      if (newAccess) {
        original.headers.Authorization = `Bearer ${newAccess}`;
        return api(original);
      }
      // Emit global logout event so RootNavigator resets to AuthStack
    }
    return Promise.reject(error);
  }
);
```

### B.2 High-Performance Recycled Feed with FlashList (Mixed View Types + Memo + Viewability)
```tsx
import React, { memo, useCallback, useRef } from 'react';
import { Text, View, StyleSheet, Pressable, type ViewToken } from 'react-native';
import { FlashList } from '@shopify/flash-list';

type FeedItem =
  | { id: string; type: 'header'; title: string }
  | { id: string; type: 'card'; title: string; price: string; imageUrl: string }
  | { id: string; type: 'ad'; sponsor: string };

const CardRow = memo(function CardRow({
  item,
  onPress,
}: {
  item: Extract<FeedItem, { type: 'card' }>;
  onPress: (id: string) => void;
}) {
  // Stable handler avoids inline closure reallocation on recycle
  const handlePress = useCallback(() => onPress(item.id), [onPress, item.id]);
  return (
    <Pressable onPress={handlePress} style={styles.card}>
      <Text style={styles.title} numberOfLines={2}>{item.title}</Text>
      <Text style={styles.price}>{item.price}</Text>
    </Pressable>
  );
});

export function PropertyFeed({
  data,
  onOpenDetail,
  onEndReached,
}: {
  data: FeedItem[];
  onOpenDetail: (id: string) => void;
  onEndReached: () => void;
}) {
  const viewabilityConfig = useRef({ itemVisiblePercentThreshold: 60, minimumViewTime: 300 }).current;
  const onViewableItemsChanged = useRef(({ viewableItems }: { viewableItems: ViewToken[] }) => {
    // Batch impression tracking — never trigger setState here!
    const ids = viewableItems.map((v) => v.item?.id).filter(Boolean);
    if (ids.length) queueImpressions(ids);
  }).current;

  const renderItem = useCallback(
    ({ item }: { item: FeedItem }) => {
      if (item.type === 'header') {
        return <View style={styles.header}><Text style={styles.headerText}>{item.title}</Text></View>;
      }
      if (item.type === 'ad') {
        return <View style={styles.ad}><Text>Sponsored: {item.sponsor}</Text></View>;
      }
      return <CardRow item={item} onPress={onOpenDetail} />;
    },
    [onOpenDetail]
  );

  return (
    <FlashList
      data={data}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      getItemType={(item) => item.type} // CRITICAL: recycles separate pools per layout type!
      estimatedItemSize={120}
      onEndReached={onEndReached}
      onEndReachedThreshold={0.4}
      viewabilityConfig={viewabilityConfig}
      onViewableItemsChanged={onViewableItemsChanged}
    />
  );
}

const styles = StyleSheet.create({
  header: { height: 48, justifyContent: 'center', paddingHorizontal: 16 },
  headerText: { fontSize: 18, fontWeight: '700' },
  card: { height: 120, padding: 16, borderBottomWidth: StyleSheet.hairlineWidth },
  title: { fontSize: 16, fontWeight: '600' },
  price: { fontSize: 15, marginTop: 8 },
  ad: { height: 90, justifyContent: 'center', alignItems: 'center' },
});
```

### B.3 Reanimated 3 Swipe-to-Dismiss Bottom Sheet (120Hz UI Thread Worklet)
```tsx
import React from 'react';
import { Dimensions, StyleSheet, View } from 'react-native';
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, {
  runOnJS,
  useAnimatedStyle,
  useSharedValue,
  withSpring,
  withTiming,
} from 'react-native-reanimated';

const { height: SCREEN_H } = Dimensions.get('window');
const DISMISS_THRESHOLD = 140;

export function BottomSheet({ onClose, children }: { onClose: () => void; children: React.ReactNode }) {
  const translateY = useSharedValue(0);

  const panGesture = Gesture.Pan()
    .onUpdate((e) => {
      'worklet';
      // Rubber-band resistance when dragging upward past 0
      translateY.value = e.translationY > 0 ? e.translationY : e.translationY * 0.15;
    })
    .onEnd((e) => {
      'worklet';
      const shouldDismiss = translateY.value > DISMISS_THRESHOLD || e.velocityY > 900;
      if (shouldDismiss) {
        translateY.value = withTiming(SCREEN_H, { duration: 220 }, (finished) => {
          if (finished) runOnJS(onClose)();
        });
      } else {
        translateY.value = withSpring(0, { damping: 20, stiffness: 220, mass: 0.8 });
      }
    });

  const sheetStyle = useAnimatedStyle(() => ({
    transform: [{ translateY: translateY.value }],
  }));

  return (
    <GestureDetector gesture={panGesture}>
      <Animated.View style={[styles.sheet, sheetStyle]}>
        <View style={styles.handle} />
        {children}
      </Animated.View>
    </GestureDetector>
  );
}

const styles = StyleSheet.create({
  sheet: {
    position: 'absolute',
    left: 0,
    right: 0,
    bottom: 0,
    backgroundColor: '#fff',
    borderTopLeftRadius: 20,
    borderTopRightRadius: 20,
    padding: 16,
    minHeight: 320,
  },
  handle: { width: 40, height: 4, borderRadius: 2, backgroundColor: '#ccc', alignSelf: 'center', marginBottom: 12 },
});
```

### B.4 Offline-First Persistent Mutation Queue (NetInfo + Exponential Backoff + Idempotency)
```typescript
import NetInfo from '@react-native-community/netinfo';
import { MMKV } from 'react-native-mmkv';
import { api } from './api';

const storage = new MMKV({ id: 'offline-queue' });
const KEY = 'pending_mutations_v1';

export interface QueuedMutation {
  idempotencyKey: string;
  endpoint: string;
  method: 'POST' | 'PUT' | 'PATCH' | 'DELETE';
  payload: unknown;
  attempts: number;
  createdAt: number;
}

function loadQueue(): QueuedMutation[] {
  const raw = storage.getString(KEY);
  return raw ? JSON.parse(raw) : [];
}

function saveQueue(q: QueuedMutation[]) {
  storage.set(KEY, JSON.stringify(q));
}

export function enqueueMutation(m: Omit<QueuedMutation, 'attempts' | 'createdAt'>) {
  const queue = loadQueue();
  queue.push({ ...m, attempts: 0, createdAt: Date.now() });
  saveQueue(queue);
  void flushMutationQueue();
}

let flushing = false;
export async function flushMutationQueue() {
  if (flushing) return;
  const net = await NetInfo.fetch();
  if (!net.isConnected || net.isInternetReachable === false) return;

  flushing = true;
  try {
    const queue = loadQueue();
    const remaining: QueuedMutation[] = [];

    for (const item of queue) {
      try {
        await api.request({
          url: item.endpoint,
          method: item.method,
          data: item.payload,
          headers: { 'Idempotency-Key': item.idempotencyKey },
        });
      } catch (err: any) {
        const status = err?.response?.status ?? 0;
        // Drop permanent 4xx validation errors (surface conflict/error to user); retry network/5xx
        if (status >= 400 && status < 500 && status !== 408 && status !== 429) {
          recordDeadLetter(item, err?.response?.data);
        } else if (item.attempts < 5) {
          remaining.push({ ...item, attempts: item.attempts + 1 });
        } else {
          recordDeadLetter(item, 'MAX_RETRIES_EXCEEDED');
        }
      }
    }
    saveQueue(remaining);
  } finally {
    flushing = false;
  }
}

function recordDeadLetter(_item: QueuedMutation, _reason: unknown) {
  // Persist to dead-letter store & notify UI banner for manual resolution
}
```


---

## Deep Dive Part C: System Design & Architecture Case Studies

### C.1 Case Study 1: Offline-First Field-Service & Inspection App

**Requirements:**
- Field technicians inspect assets in basements, rural highways, and elevators with **zero connectivity for 8–12 hours**.
- Must support creating work orders, capturing 10–30 compressed photos per inspection, signing digitally, and syncing reliably without duplicates or lost edits once back online.

**Architecture Diagram:**
```text
UI Screens (React Navigation + FlashList)
       │ reactive observables
       ▼
Local Source of Truth: SQLite / WatermelonDB (WAL mode, indexed queries)
       │                                    │
   Outbox Table                      Encrypted Local File Store
 (idempotency_key, op,            (compressed WebP/JPEG thumbnails
  entity_id, version, state)       + upload status: pending/done)
       │                                    │
       └──────────── Sync Engine ───────────┘
           (NetInfo + AppState + BackgroundTask)
                  │ delta pull (cursor=last_pulled_at)
                  │ batch push (idempotent, chunked)
                  ▼
         Backend Sync API (Postgres + S3 Presigned Multipart URLs)
```

**Key Engineering Decisions:**
1. **Local-First Read/Write:** UI *never* awaits the network for work-order mutations. Writes commit atomically to SQLite inside a transaction alongside an `outbox` row. UI updates instantly (<16ms).
2. **Conflict Resolution Policy (Per-Field, Not Blind LWW):**
   - **Device clocks lie!** Never trust client `updated_at` for Last-Write-Wins (LWW). Use **server-assigned logical version numbers (`version`) / Lamport timestamps**.
   - **Non-overlapping edits** (Tech edited `notes`, Dispatcher edited `priority`): auto-merge at field level.
   - **Same-field conflict** on critical fields (e.g., `status` or `safety_pass`): preserve both values, mark row `needs_review`, and show a clean side-by-side resolution banner to the supervisor.
   - **Append-only entities** (inspection photos, timestamped logs): union merge with UUIDv7 client IDs (zero collision!).
3. **Media Upload Resilience:** Downscale photos natively (`max 1600px`, JPEG 78%) before saving so 30 photos = ~6 MB instead of 120 MB. Upload via **S3 presigned URLs** *independently* of JSON metadata sync; retry failed chunks in background; delete local full-res cache only after server confirms HTTP `200` + matching SHA-256 checksum.
4. **Pagination & Cold Boot:** Never `JSON.parse()` 50,000 work orders into JS memory. Store them indexed in SQLite/WatermelonDB and query visible windows lazily.

---

### C.2 Case Study 2: High-Security Fintech Super-App (Payments, Security, OTA & Performance Budgets)

**Non-Functional Budgets (Enforced in CI):**
- Cold start TTI: **< 1.4s** on mid-tier Android (Snapdragon 695, 4 GB RAM).
- JS bundle size: **< 3.5 MB** compressed Hermes bytecode; OTA patch delta **< 600 KB**.
- Crash-free sessions: **> 99.85%** | Android ANR rate: **< 0.25%**.
- Zero secrets in JS bundle, zero PII in logs/screenshots/crash breadcrumbs.

**Security-in-Depth Layers:**
1. **Transport & API Integrity:**
   - **TLS 1.3 + SPKI Public-Key Pinning** (always ship **2 pins**: current leaf/intermediate + backup CA pin + kill-switch TTL so cert rotation never bricks older app versions!).
   - **Device Attestation:** iOS **App Attest** / Android **Play Integrity API** nonce-verified by backend on login, device binding, and high-value transfers.
2. **Runtime & Storage Hardening:**
   - Tokens live exclusively in **iOS Keychain (`WHEN_UNLOCKED_THIS_DEVICE_ONLY`) / Android StrongBox Keystore** with biometric prompt (`BIOMETRY_CURRENT_SET` — invalidated if a new fingerprint is enrolled!).
   - **Jailbreak / Root / Frida / Debugger detection** (soft-fail warning + server risk scoring, never rely purely on client boolean!).
   - Screen capture blocking: Android `WindowManager.LayoutParams.FLAG_SECURE`; iOS blank privacy overlay view on `AppState === 'inactive'` / `background` (hides balances in app switcher!).
3. **Signed OTA Updates with Automatic Rollback Watchdog:**
   - Self-hosted / enterprise OTA server verifies **Ed25519 cryptographic signature** of every downloaded JS bundle before swapping.
   - **Crash-loop watchdog:** New bundle starts in `PENDING` state. If the app crashes before calling `notifyAppReady()` (after first screen renders successfully) — or hits 2 crashes within 10s — the native bootloader **automatically rolls back** to the last `CONFIRMED` bundle (or embedded binary bundle).
   - **Compatibility gate:** Gate OTA rollouts strictly by `appVersion` + `nativeFingerprint` so a JS update expecting a new TurboModule never reaches an older binary!
4. **Performance Architecture:**
   - Hermes AOT + `inlineRequires: true` in `metro.config.js` + lazy **TurboModules** + **feature-flag gated screen imports**.
   - **Brownfield / Mini-app isolation** for partner services (WebView with strict allowlisted origin + minimal message bridge OR versioned RN chunks).

---

## Deep Dive Part D: Production Debugging & Performance War Stories

### War Story 1: 4.8-Second Cold Start & White Flash on Low-End Android
- **Symptom:** Play Vitals reported p90 cold start > 4.8s on Galaxy A13 / Redmi devices with a 2-second blank white screen before the splash faded.
- **Tooling / Evidence:** **Perfetto / Android Studio Systrace** + RN startup markers (`app_start → js_loaded → first_render`) revealed: 1,400ms parsing `index.android.bundle` (Hermes was accidentally disabled on one build flavor!) + 1,100ms synchronously executing top-level imports (Moment.js locales, Lottie JSON, Firebase, Sentry) before `AppRegistry.registerComponent`.
- **Root Cause:** (1) `hermesEnabled=false` in a custom release flavor override, (2) eager module evaluation + synchronous `AsyncStorage` + blocking splash hide on 3 sequential network calls.
- **Exact Fix:** (1) Enabled Hermes across *all* flavors, (2) turned on `inlineRequires: true` in Metro, (3) moved non-critical SDK init (analytics, push registration) to `InteractionManager.runAfterInteractions`, (4) painted cached MMKV skeleton immediately and dropped `BootSplash` in <100ms after first frame. Cold start fell **4.8s → 1.3s**.
- **Prevention:** CI macrobenchmark check fails PR if release bundle loses `.hbc` magic header or exceeds bundle size budget.

### War Story 2: Production-Only Crash on Android Release APK (Worked Fine in Debug!)
- **Symptom:** Release APK crashed instantaneously on pressing "Scan QR / Pay" with `java.lang.NoSuchMethodException` or `NullPointerException` on deserialized API JSON; Debug build had zero issues.
- **Tooling / Evidence:** Decoded stack trace using `retrace` + R8 `mapping.txt` showed Kotlin DTO field names obfuscated to `a`, `b`, `c` and native SDK reflection class stripped out.
- **Root Cause:** Android **R8 (`minifyEnabled true`)** shrinks and renames classes accessed via reflection (Gson/Moshi, custom native modules, Firebase/payment SDKs) when missing `-keep` rules.
- **Exact Fix:** Added targeted `-keep` rules in `proguard-rules.pro` (keeping DTOs annotated with `@Keep` / `@SerializedName` and vendor SDK reflection entrypoints) rather than disabling R8 globally.
- **Prevention:** Added mandatory **release-mode (`minifyEnabled true`) Detox/Maestro smoke test** on Android emulator in CI before merging PRs touching native deps.

### War Story 3: Scroll Jank (24fps) & Memory Ballooning in Property Photo Feed
- **Symptom:** Scrolling 200+ listing cards on iOS & Android stuttered visibly; Android OOM-killed the app after 3 minutes of fast scrolling.
- **Tooling / Evidence:** **Flipper / RN Perf Monitor** showed JS thread pinned at 98% and UI RAM climbing past 680 MB. Xcode Memory Graph showed decoded 4000×3000 raw bitmap images retained per offscreen `<Image>` inside `<ScrollView>` + `FlatList` without proper image caching/downscaling.
- **Root Cause:** (1) Backend served raw 4 MB camera JPEGs into 140×140dp thumbnails (each decoded RGBA bitmap consumes `4000 × 3000 × 4 bytes = 48 MB` RAM!), (2) inline object styles + un-memoized rows re-rendering on every parent scroll state change.
- **Exact Fix:** (1) Added CDN resize query (`?w=400&format=webp`), (2) migrated `FlatList` → **`FlashList`** with `getItemType` + `estimatedItemSize`, (3) switched `<Image>` → **`expo-image` / `FastImage`** with memory+disk cache limits and `recyclingKey={item.id}`. RAM dropped **680 MB → 115 MB**, steady **60/120fps**.
- **Prevention:** Automated image dimension guardrail warns in dev whenever intrinsic image resolution > 3× rendered box size.

### War Story 4: Android ANR Spike (1.1% — Over Google Play's 0.47% Bad-Behavior Threshold)
- **Symptom:** Play Console warned app ranking would be throttled due to ANR rate hitting 1.1% on Android 12–14 devices.
- **Tooling / Evidence:** Play Console ANR stack traces showed `main` thread blocked inside `SharedPreferencesImpl.awaitLoadedLocked()` / synchronous Binder IPC inside `Activity.onCreate()` and `BroadcastReceiver.onReceive()`.
- **Root Cause:** Legacy third-party SDK initializing synchronously on the Main Thread during cold start + synchronous disk I/O inside RN's old `AsyncStorage` migration helper.
- **Exact Fix:** (1) Migrated hot KV reads/writes to **MMKV** (memory-mapped C++ via JSI — microsecond latency, zero Binder locks), (2) moved SDK initialization onto a Kotlin coroutine `Dispatchers.IO` background worker, (3) audited all `BroadcastReceiver`s to call `goAsync()` or enqueue `WorkManager`. ANR dropped **1.1% → 0.14%**.
- **Prevention:** Weekly Play Vitals ANR alert + StrictMode disk/network-on-main-thread checks enabled in debug builds.

### War Story 5: Infinite Token-Refresh Loop Causing 429 Outage on Backend
- **Symptom:** When a mobile release shipped a bad refresh endpoint response format, 100k phones hammered `/v1/auth/refresh` 20× per second, DDoSing our own auth service.
- **Tooling / Evidence:** Backend ALB logs showed 401 → `/refresh` → 401 → `/refresh` cascades coming from the same `device_id`.
- **Root Cause:** Axios interceptor called `api.post('/refresh')` using the *same* intercepted Axios instance without a `_retried` guard or single-flight lock — and retried on `500/429` infinitely!
- **Exact Fix:** (1) Used an un-intercepted `bareAxios` instance for `/refresh`, (2) enforced **single-flight promise deduplication** + `_retried = true` flag, (3) cleared tokens and navigated cleanly to Login on `401/403` from `/refresh`, (4) added exponential backoff with jitter on `5xx/429`.
- **Prevention:** Unit tests specifically simulate 10 concurrent 401 responses and assert `/refresh` is invoked **exactly 1 time** and failing refresh triggers logout without looping.

---

## Deep Dive Part E: 25+ Additional Senior / Staff Interview Questions & Deep Answers

1. **Q: How does Yoga Flexbox in React Native differ from CSS Flexbox on the web?**
   - **A:** (1) Default `flexDirection` is **`column`** (web is `row`), (2) `flex: 1` means `flexGrow: 1, flexShrink: 1, flexBasis: 0` (web differs slightly), (3) `position: 'fixed'` and `sticky` don't exist natively (`absolute` only, sticky headers require list APIs), (4) no CSS cascade/inheritance except `<Text>` inside `<Text>`, (5) unitless dimensions are **dp/pt** (density-independent pixels), never `px`/`rem`/`em`.

2. **Q: Why does Android ignore `shadowColor`/`shadowOffset`/`shadowOpacity`?**
   - **A:** Those are **iOS CoreAnimation (`CALayer`)** properties only. Android uses **`elevation`** (Material shadow cast by Z-depth, requires a solid `backgroundColor` and breaks if `overflow: 'hidden'` clips it!). On RN 0.76+ New Architecture, CSS `boxShadow` works cross-platform.

3. **Q: Explain `InteractionManager.runAfterInteractions()` and when to use it.**
   - **A:** Delays expensive JS work (heavy data transform, analytics flush, fetching secondary tabs) until active touch gestures and **navigation screen transitions finish animating** — eliminating dropped frames when pushing a new screen.

4. **Q: What causes `useEffect` race conditions on fast search/navigation in RN?**
   - **A:** Typing "a" → "ab" → "abc" fires 3 async requests; if "a" resolves *last*, it overwrites "abc" results! Fix with `AbortController` in `useEffect` cleanup (or **TanStack Query** automatic cancellation/keying).

5. **Q: How does `react-native-screens` drastically reduce native memory?**
   - **A:** Replaces JS `<View>`-based screen stacks with native `UIViewController` (iOS `UINavigationController`) and Android `Fragment`s, plus **`freezeOnBlur`** (powered by `react-freeze`) which suspends background screen re-renders so Redux/Context updates never waste CPU on hidden screens!

6. **Q: Difference between `AppState` values `'active'`, `'background'`, and `'inactive'`?**
   - **A:** `'active'` = foreground & interactive. `'background'` = minimized / another app visible (pause heavy polling/timers, stop camera). `'inactive'` (**iOS only**!) = transient state (Control Center pulled down, incoming call banner, app switcher open → immediately show privacy blur overlay for fintech apps!).

7. **Q: How do you handle Keyboard Avoidance reliably across iOS and Android?**
   - **A:** Android `windowSoftInputMode="adjustResize"` shrinks the root window automatically (except when edge-to-edge is enabled on API 35+, where you must handle `WindowInsets.ime()`!). On iOS use `KeyboardAvoidingView` (`behavior="padding"` + exact `keyboardVerticalOffset` for header height) or **`react-native-keyboard-controller`** for synchronized 120Hz frame-by-frame native keyboard tracking!

8. **Q: Why does a `TextInput` cursor jump or lag on fast typing in RN?**
   - **A:** Classic controlled-component round-trip bug: JS lags behind native `UITextField`/`EditText`, sending an old `value` prop back and snapping the cursor! Fix: keep input text light (no heavy formatting/regex in `onChangeText` on the same component driving a huge tree), use `defaultValue` + ref when possible, or debounce derived searches.

9. **Q: What is `PixelRatio.roundToNearestPixel()` and why do `1px` borders disappear on Android?**
   - **A:** On 2.75× or 3.5× density screens, fractional dp values can alias to 0 or 2 physical pixels creating blurry/missing hairlines. Always use **`StyleSheet.hairlineWidth`** for crisp 1-physical-pixel dividers.

10. **Q: Explain `hitSlop` and `pressRetentionOffset` for mobile accessibility.**
    - **A:** WCAG / Apple HIG / Material require minimum **44–48dp tap targets**. For a tiny 20×20 icon button, add `hitSlop={{ top: 12, bottom: 12, left: 12, right: 12 }}` to expand touch detection area without changing visual layout.

11. **Q: Why is `StyleSheet.create` preferred (and what does it actually do)?**
    - **A:** Validates style keys/values in dev (catches typos early), keeps style objects out of inline render closures (preserves referential equality for `React.memo`), and enables cleaner readability. Note: since Fabric/modern RN, it no longer sends numeric IDs over the bridge, but avoiding inline `{ margin: 8 }` inside recycled list rows still saves GC churn.

12. **Q: How do you decide between `MMKV`, `AsyncStorage`, `SQLite` / `WatermelonDB`, and `Keychain/Keystore`?**
    - **A:** **Keychain/Keystore** = secrets, tokens, encryption keys (<1 KB, hardware-backed). **MMKV** = fast sync KV prefs, feature flags, small cached payloads (JSI mmap, 30× faster than AsyncStorage, supports encryption). **SQLite / WatermelonDB / PowerSync** = large structured relational data, offline-first search/sort/filter, outbox queues. **Avoid `AsyncStorage`** for new performance-sensitive paths.

13. **Q: What is an Expo Dev Client vs Expo Go vs Bare Workflow?**
    - **A:** **Expo Go** = prebuilt sandbox app with fixed native SDKs (cannot add custom native libraries like custom Bluetooth/Payment SDKs). **Expo Dev Client** (Prebuild / CNG — Continuous Native Generation) = compiles *your own* custom native binary from `app.json` + Config Plugins while keeping fast Metro JS reloads. **Bare RN** = manually maintained `ios/` & `android/` directories (full control, harder upgrades).

14. **Q: How do you upgrade React Native cleanly across major versions?**
    - **A:** Use **React Native Upgrade Helper** (`react-native-community/upgrade-helper`) to diff exact template changes in `ios/`, `android/`, `metro.config.js`, and `package.json`. Audit third-party native library New Architecture compatibility (`reactnative.directory`) **before** upgrading; upgrade one minor step at a time on a dedicated branch; test *release* builds on real devices.

15. **Q: Explain Universal Links (iOS) vs App Links (Android) vs Custom URL Schemes (`myapp://`).**
    - **A:** Custom schemes (`myapp://`) can be **hijacked** by any malicious app registering the same scheme and fail gracefully if your app isn't installed. Universal Links (`https://app.com/.well-known/apple-app-site-association`) and App Links (`assetlinks.json` + `android:autoVerify="true"`) cryptographically prove **domain ownership**, open seamlessly when installed, and fall back cleanly to the website when uninstalled.

16. **Q: How do you debug a native iOS/Android crash when JS Sentry shows nothing?**
    - **A:** JS error boundaries & `ErrorUtils.setGlobalHandler` **cannot catch native crashes** (C++ `SIGSEGV`, Java `NullPointerException`, iOS `EXC_BAD_ACCESS`, OOM kills!). Use native crash SDKs (**Crashlytics / Sentry Native**) + upload **`.dSYM`**, R8 **`mapping.txt`**, and unstripped **`.so` symbols**; check Xcode Organizer / Play Console for `SIGKILL` (Jetsam/OOM has no stack trace!).

17. **Q: How do iOS Push Notifications (APNs) & Android (FCM) work under the hood, and what breaks background delivery?**
    - **A:** App registers with OS → receives device token → sends token to backend. **Foreground** pushes hit JS listener directly; **Background/Quit** pushes display via OS notification tray (data-only/silent pushes are **heavily throttled** by iOS Battery & Android Doze Mode — never rely on silent push for guaranteed sync!).

18. **Q: Why does a `Modal` flicker or fail to open another `Modal` on iOS?**
    - **A:** UIKit only allows presenting **one modal `UIViewController` per parent** at a time. Closing Modal A and immediately opening Modal B before A's dismissal animation finishes fails silently on iOS! Fix: trigger Modal B inside `onDismiss` callback or use a **React Navigation modal stack / native overlay / portal** instead of stacked RN `<Modal>`s.

19. **Q: What is `Hermes` sourcemap composition and why are production JS stack traces sometimes pointing to wrong lines?**
    - **A:** Release builds compile TS → JS (Metro produces map #1) → Hermes `.hbc` (Hermes produces map #2). If you upload *only* the Metro map, bytecode offsets decode to garbage! Always run `compose-source-maps.js` (automatic in RN Gradle/Xcode scripts & Sentry plugin) to produce the single composed sourcemap matching that exact build ID.

20. **Q: How do you prevent `FlatList` / `FlashList` blank white spaces when scrolling fast?**
    - **A:** Increase `windowSize` slightly (careful with RAM), tune `initialNumToRender` / `maxToRenderPerBatch`, provide accurate `estimatedItemSize` (FlashList) or `getItemLayout` (FlatList fixed rows), simplify deep row hierarchies, avoid heavy blur/shadows inside cells, and recycle image views (`recyclingKey`).

21. **Q: Explain `useCallback` / `React.memo` pitfalls in React Native.**
    - **A:** Wrapping every component blindly adds comparison overhead. Use `React.memo` where **renders are frequent & subtrees are non-trivial** (list rows, chart tiles, bottom-sheet content). Remember: passing an inline style array `[styles.row, { opacity: 1 }]` or inline `() => {}` arrow prop **defeats `React.memo`** on every parent render!

22. **Q: How do you handle Biometric Authentication securely (so an attacker can't just patch the JS boolean `isAuthenticated = true`)?**
    - **A:** **Never** gate secrets on a simple `LocalAuthentication.authenticateAsync()` boolean! Instead, generate an **asymmetric keypair inside the iOS Secure Enclave / Android StrongBox** requiring biometric unlock to sign a **server-issued cryptographic challenge (nonce)**. Server verifies the signature — impossible to bypass by hooking JS/Frida!

23. **Q: What is `patch-package` and when is it safe vs dangerous?**
    - **A:** Persists small hotfixes inside `node_modules/` across `npm install` via `postinstall`. Safe for **temporary 1–5 line upstream bugfixes** with a linked GitHub issue/PR and an expiration comment. Dangerous for large forks or native ABI hacks that silently break on upgrades.

24. **Q: How do you test React Native apps effectively (Testing Pyramid)?**
    - **A:** **Unit (Jest)** for pure business logic, reducers, formatters, API interceptors. **Component/Integration (React Native Testing Library)** querying by accessibility role/label (never internal state). **Native E2E (Maestro / Detox)** for golden flows (login, search, checkout, deep links, offline toggle) running against release builds on CI emulators/Device Farm.

25. **Q: What metrics belong on your Mobile Release Health Dashboard?**
    - **A:** Crash-free **sessions** & **users** (target >99.5–99.85%), **ANR rate** (<0.47%), **OOM/Jetsam** rate, **Cold & Warm start TTI** (p50/p90/p99), **Frozen Frames** (>700ms) & **Slow Frames** (>16ms), **API error rate & latency** by endpoint/app version, and **adoption % per build / OTA patch** with instant rollback trigger.


---

## Deep Dive Part F: Native Configs, Deep Linking Specs, Metro & E2E Blueprints

### F.1 Production `metro.config.js` (Inline Requires, Asset Tuning & Bundle Analysis)
```javascript
const { getDefaultConfig, mergeConfig } = require('@react-native/metro-config');

const config = {
  transformer: {
    getTransformOptions: async () => ({
      transform: {
        // Delays module evaluation until first require() call → HUGE cold-start TTI win!
        inlineRequires: true,
        experimentalImportSupport: false,
      },
    }),
  },
  resolver: {
    // Prefer modern platform/native entrypoints cleanly
    sourceExts: ['jsx', 'js', 'ts', 'tsx', 'json', 'cjs', 'mjs'],
  },
};

module.exports = mergeConfig(getDefaultConfig(__dirname), config);
```
- **Inspecting Bundle Bloat:** Generate a visual treemap with `react-native-bundle-visualizer` or `source-map-explorer`:
  ```bash
  npx react-native bundle --platform android --dev false \
    --entry-file index.js --bundle-output /tmp/out.bundle \
    --sourcemap-output /tmp/out.bundle.map
  npx source-map-explorer /tmp/out.bundle /tmp/out.bundle.map
  ```
- Classic top offenders discovered in audits: `moment` locales (replace with `dayjs` / `date-fns`), full `lodash` import (`import _ from 'lodash'` instead of `lodash/debounce`), unoptimized inline SVG/JSON Lottie assets, duplicate React/zod versions in monorepos.

---

### F.2 Deep Linking Verification Files (Exact Production Specs)

#### iOS Universal Links — `https://app.example.com/.well-known/apple-app-site-association`
*(Served over HTTPS with `Content-Type: application/json`, **NO `.json` extension**, **NO redirects**, HTTP `200`!)*
```json
{
  "applinks": {
    "apps": [],
    "details": [
      {
        "appIDs": ["ABCDE12345.com.example.mobile"],
        "components": [
          { "/": "/listings/*", "comment": "Property detail deep link" },
          { "/": "/checkout/return*", "comment": "Payment redirect callback" },
          { "/": "/admin/*", "exclude": true, "comment": "Keep admin web-only" }
        ]
      }
    ]
  }
}
```

#### Android App Links — `https://app.example.com/.well-known/assetlinks.json`
```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.mobile",
      "sha256_cert_fingerprints": [
        "AA:BB:CC:11:22:33:...:FF"
      ]
    }
  }
]
```
- **Gotcha interviewers love:** On Google Play App Signing, you MUST put the **Play Store Signing Key SHA-256** (from Play Console → App Integrity), NOT just your local upload keystore SHA-256 — otherwise App Links silently fall back to Chrome in production!
- Verify on Android: `adb shell pm get-app-links com.example.mobile` (look for `verified` status).

---

### F.3 Android `proguard-rules.pro` & Release Gradle Essentials
```proguard
# Keep React Native bridge/JSI/TurboModule annotations & entrypoints
-keepclassmembers class * {
  @com.facebook.react.bridge.ReactMethod <methods>;
  @com.facebook.proguard.annotations.DoNotStrip *;
}
-keep @com.facebook.proguard.annotations.DoNotStrip class * { *; }

# Keep Gson / Moshi / kotlinx.serialization JSON DTOs
-keepattributes Signature, *Annotation*, EnclosingMethod, InnerClasses
-keepclassmembers class com.example.mobile.models.** { *; }

# Reanimated & Gesture Handler reflection safety
-keep class com.swmansion.reanimated.** { *; }
-keep class com.facebook.hermes.unicode.** { *; }
-keep class com.facebook.jni.** { *; }
```
```gradle
// android/app/build.gradle (release hardening highlights)
android {
  buildTypes {
    release {
      minifyEnabled true          // R8 shrink + obfuscate
      shrinkResources true        // drop unused drawables/strings
      proguardFiles getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro"
      // Split APKs per ABI when distributing outside Play Store (.aab handles this automatically!)
      signingConfig signingConfigs.release
    }
  }
  packagingOptions {
    jniLibs {
      useLegacyPackaging false    // smaller compressed AAB + faster installs on API 23+
    }
  }
}
```

---

### F.4 Maestro E2E Golden-Flow Test Blueprint (Release Build Verification)
```yaml
# .maestro/checkout_flow.yaml — Runs deterministically against real release binary
appId: com.example.mobile
env:
  TEST_USER_EMAIL: qa@example.com
---
- launchApp:
    clearState: true
- assertVisible: "Explore Listings"
- tapOn:
    id: "search-input"
- inputText: "Salmiya Villa"
- pressKey: Enter
- scrollUntilVisible:
    element:
      id: "listing-card-0"
    direction: DOWN
- tapOn:
    id: "listing-card-0"
- assertVisible: "Schedule Viewing"
- tapOn: "Schedule Viewing"
- assertVisible: "Booking Confirmed"
# Verify deep link cold-boot handling
- openLink: "https://app.example.com/listings/9842"
- assertVisible:
    id: "listing-detail-header"
```
- **Why teams prefer Maestro over Detox for many RN apps:** Zero native test-harness rebuild, declarative YAML, resilient auto-waiting against animations, runs identically against iOS Simulator & Android Emulator **release** builds (catching R8/Hermes bugs that debug-mode tests miss!).

---

### F.5 Senior/Staff Mobile Performance & Release Audit Checklist

- **Engine & Startup:** Hermes enabled on **ALL** build flavors; `inlineRequires: true` in Metro; lazy TurboModules; splash screen dismissed as soon as cached UI paints (never wait on 3 API calls!); cold-start benchmark < 1.5s p90 on mid-tier Android.
- **Rendering & Memory:** FlashList for every list > 20 items (`getItemType` + `estimatedItemSize`); CDN-resized images (`w=` matching box × `PixelRatio`) + `expo-image`/`FastImage` with recycling key; Reanimated `'worklet'` for all gestures/scroll animations; `freezeOnBlur: true` in React Navigation screens; zero `setState` inside scroll/gesture handlers.
- **Security & Compliance:** Hardware-backed Keychain/Keystore for tokens; no hardcoded secrets in JS bundle; TLS 1.3 + SPKI cert pinning with **backup pin + kill-switch TTL**; `FLAG_SECURE` / iOS privacy overlay on sensitive screens; Privacy Manifest (`PrivacyInfo.xcprivacy`) updated for Apple App Store; Android `targetSdk` current for Play Store.
- **Observability & Release:** Composed Hermes sourcemap + `.dSYM` + R8 `mapping.txt` + `.so` symbols uploaded automatically in CI; staged rollout (1% → 10% → 50% → 100%) on Play/App Store; Ed25519-signed OTA with crash-loop rollback watchdog gated by `nativeFingerprint`; force-update / soft-update banner wired to backend minimum supported app version config.
