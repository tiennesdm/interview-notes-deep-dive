# React Native Learning Guide: From Absolute Beginner to Production Mastery

> **A complete, hands-on course book.** This guide teaches you React Native the way experienced mobile engineers wish they had learned it: step by step, in plain English, with mental models, visual diagrams, runnable code, real projects, and worked exercises.

---

## Course Overview

Welcome to **React Native** — the framework that lets you build real, native iOS and Android apps using JavaScript (or TypeScript) and React.

Unlike web apps wrapped inside a mobile browser (WebViews), React Native renders **genuine native platform views**. When you write `<View>` in React Native, iOS creates a real `UIView` and Android creates a real `android.view.View`. When you write `<Text>`, iOS creates a real `UILabel` (via Fabric text layout) and Android creates a real `TextView`. Your users get native scrolling physics, native accessibility, native gestures, and native feel — while you write one unified codebase.

### Who This Book Is For
- **Total beginners to mobile development** who know basic JavaScript and a little React (or are willing to pick up JSX and `useState` as we go).
- **Web developers** transitioning to iOS and Android who want to know what carries over and what changes.
- **Intermediate builders** who have hacked together a demo app and now want to understand navigation, persistence, permissions, architecture, performance, and shipping to the App Store and Google Play.

### Prerequisites
- Comfort with basic JavaScript: variables (`const`/`let`), arrow functions, destructuring, array methods (`.map`, `.filter`), `async`/`await`, and ES modules (`import`/`export`).
- Basic React intuition helps (components, JSX, props, `useState`, `useEffect`), though we reinforce every concept when it appears.
- A computer (macOS, Windows, or Linux) with **Node.js 20+ LTS** installed and a smartphone (iOS or Android) with **Expo Go** installed — or an emulator/simulator.

### Recommended Study Timeline

| Phase | Modules | Duration | Daily Pace | Goal |
| :--- | :--- | :--- | :--- | :--- |
| **Week 1** | Modules 1–2 | 5–7 days | 60–90 min | Environment set up; build clean layouts with core components & Flexbox. |
| **Week 2** | Module 3 | 7 days | 60–90 min | Multi-screen navigation, forms, APIs, local storage, permissions & hardware. |
| **Week 3** | Module 4 | 7 days | 60–90 min | New Architecture mental model, Reanimated, FlashList, offline-first, EAS release. |
| **Week 4** | Modules 5–7 | 7 days | 90 min | Build all 3 mini-projects, solve all 10 exercises, pass the mastery checklist. |

### Learning Objectives
By the end of this course, you will be able to:
1. Initialize, run, debug, and structure a modern React Native app with Expo and TypeScript.
2. Build responsive, cross-platform mobile interfaces using core primitives and Flexbox.
3. Implement Stack, Tab, and Drawer navigation with type-safe route parameters.
4. Handle forms, keyboard avoidance, REST API requests, loading/error states, and cancellation.
5. Persist data cleanly with `AsyncStorage` and `MMKV`, and request OS permissions safely.
6. Explain how the **New Architecture** (JSI, Fabric, TurboModules, Hermes) eliminates the legacy JSON bridge.
7. Build 60–120 fps animations and gestures with Reanimated and Gesture Handler.
8. Optimize long lists with `FlashList`, design offline-first sync, configure deep linking, and ship with Expo CNG & EAS Build.

---

## Table of Contents

- [Module 1: Absolute Beginner — Setup, Mental Model & First App](#module-1-absolute-beginner--setup-mental-model--first-app)
  - 1.1 The Analogy: A Universal Theater Director
  - 1.2 Choosing Your Setup: Expo vs. Bare React Native CLI
  - 1.3 Installing Your Tools & Creating Your First App
  - 1.4 Anatomy of a Starter Project
  - 1.5 Your First Working App — Line by Line
- [Module 2: Core Foundations — Components, Flexbox, Styling & State](#module-2-core-foundations--components-flexbox-styling--state)
  - 2.1 Web HTML vs. React Native Primitives
  - 2.2 The Big Six Core Components (`View`, `Text`, `Pressable`, `Image`, `ScrollView`, `FlatList`)
  - 2.3 `StyleSheet.create` & Styling Rules on Mobile
  - 2.4 Flexbox on Mobile (The Column-First World)
  - 2.5 Props, State & Unidirectional Data Flow
  - 2.6 Platform-Specific Styling & Safe Areas
- [Module 3: Intermediate Builder Level — Navigation, Data, Storage & Device APIs](#module-3-intermediate-builder-level--navigation-data-storage--device-apis)
  - 3.1 React Navigation: Stack, Tab & Drawer
  - 3.2 Forms, `TextInput` & Keyboard Handling
  - 3.3 Talking to APIs Safely (`fetch`, Loading/Error States, `AbortController`)
  - 3.4 Local Persistence: `AsyncStorage` vs. `MMKV`
  - 3.5 Permissions, Camera, Maps & Push Notifications
- [Module 4: Advanced Mastery — Architecture, 60fps Motion, Performance & Shipping](#module-4-advanced-mastery--architecture-60fps-motion-performance--shipping)
  - 4.1 The New Architecture: JSI, Fabric, TurboModules & Hermes
  - 4.2 Animations & Gestures: Reanimated & Gesture Handler
  - 4.3 Rendering Lists at Scale: `FlatList` Tuning vs. `FlashList`
  - 4.4 Offline-First Architecture & Sync Queues
  - 4.5 Deep Linking & Universal Links
  - 4.6 Native Modules & When to Drop Down to Swift/Kotlin
  - 4.7 Expo CNG, EAS Build & App Store / Google Play Release
- [Module 5: 3 Progressive Mini-Projects (Complete Runnable Code)](#module-5-3-progressive-mini-projects-complete-runnable-code)
  - Project 1: Daily Habit Counter (Beginner)
  - Project 2: Weather & Saved Cities App (Intermediate)
  - Project 3: Offline-Ready Expense Tracker (Advanced)
- [Module 6: 10 Practice Exercises WITH Complete Solutions](#module-6-10-practice-exercises-with-complete-solutions)
- [Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist](#module-7-common-beginner-mistakes--self-assessment-mastery-checklist)

---

## Module 1: Absolute Beginner — Setup, Mental Model & First App

### 1.1 The Analogy: A Universal Theater Director

Imagine you are a **theater director** who writes one script for a play. You want the play performed in **two different cities**: Tokyo (iOS) and Berlin (Android).

- **WebView approach (hybrid web apps):** You film yourself reading the script in a studio and project the video inside a theater in each city. It runs fast to set up, but the audience immediately notices it feels like a movie, not live theater.
- **Pure Native approach (Swift + Kotlin):** You write two completely separate scripts, hire two separate writers, and maintain two separate productions. Amazing quality, double the cost and effort.
- **React Native approach:** You write **one script** describing *what* the scene should be ("a card with a bold title, a photo, and a tap button"). Then a **native stage crew** in Tokyo builds it out of real iOS props (`UIView`, `UILabel`, `UIImageView`), and a **native stage crew** in Berlin builds it out of real Android props (`ViewGroup`, `TextView`, `ImageView`).

```text
                Your React Native Code (JavaScript / TypeScript)
                                      │
                   "Render a Card with Title & Pressable"
                                      │
                    ┌─────────────────┴─────────────────┐
                    ▼                                   ▼
            iOS Native Engine                 Android Native Engine
        (UIView / Core Animation)         (android.view.View / Skia)
                    │                                   │
                    ▼                                   ▼
            Real iPhone App                   Real Android App
```

### 1.2 Choosing Your Setup: Expo vs. Bare React Native CLI

For almost every new project today — from weekend experiments to apps with millions of users — **start with Expo**.

| Feature | Expo (Recommended) | Bare RN CLI |
| :--- | :--- | :--- |
| Initial setup time | ~2 minutes | 30–60 minutes (Xcode/Gradle) |
| Run on your phone instantly | Yes (via Expo Go / Dev Client) | Requires USB + native build |
| Access native APIs (camera, maps, etc.) | Pre-built, maintained `expo-*` packages | Manual install & native linking |
| Write custom Swift/Kotlin code | **Yes** (Config Plugins & Expo Modules / CNG) | Yes (direct edit) |
| Cloud builds for iOS on Windows/Linux | **Yes** (EAS Build) | No (Mac required for iOS) |

### 1.3 Installing Your Tools & Creating Your First App

Let's verify Node.js is installed, then create a fresh TypeScript project using Expo.

```bash
# 1. Verify Node.js (20+ LTS recommended)
node -v

# 2. Create a new React Native project with Expo
npx create-expo-app@latest hello-mobile --template blank-typescript

# 3. Enter the folder and start the development server
cd hello-mobile
npx expo start
```

When `npx expo start` finishes, a **QR code** appears in your terminal:
- **iPhone:** Open the default Camera app, scan the QR code, and tap the banner to open in **Expo Go**.
- **Android:** Open the **Expo Go** app and scan the QR code.
- **Simulator/Emulator:** Press `i` for iOS Simulator (macOS) or `a` for Android Emulator.

### 1.4 Anatomy of a Starter Project

```text
hello-mobile/
├── App.tsx           # Your root screen component (entry UI)
├── index.ts          # Registers App with the native runtime
├── app.json          # App name, icon, splash screen, bundle IDs, plugins
├── package.json      # JS dependencies and scripts
├── tsconfig.json     # TypeScript settings
└── assets/           # Local images, fonts, icons
```

> **Note:** When you save changes to `App.tsx`, **Fast Refresh** updates your phone screen in under a second *without* losing your current component state.

### 1.5 Your First Working App — Line by Line

Replace the contents of `App.tsx` with this interactive greeting card app:

```tsx
import React, { useState } from 'react';
import { StyleSheet, Text, View, Pressable } from 'react-native';
import { StatusBar } from 'expo-status-bar';

export default function App() {
  // 1. Reactive state: changing tapCount re-renders the UI automatically
  const [tapCount, setTapCount] = useState(0);

  // 2. Event handler triggered when the user taps the button
  const handlePress = () => {
    setTapCount((previous) => previous + 1);
  };

  return (
    // 3. View is your layout container (like a <div>, but native & Flexbox by default)
    <View style={styles.container}>
      <StatusBar style="dark" />

      {/* 4. Every visible string MUST live inside a <Text> component */}
      <Text style={styles.badge}>DAY 1</Text>
      <Text style={styles.title}>Hello, Mobile World!</Text>
      <Text style={styles.subtitle}>
        You have tapped the button {tapCount} {tapCount === 1 ? 'time' : 'times'}.
      </Text>

      {/* 5. Pressable gives us full control over pressed visual feedback */}
      <Pressable
        onPress={handlePress}
        style={({ pressed }) => [
          styles.button,
          pressed && styles.buttonPressed,
        ]}
      >
        <Text style={styles.buttonText}>Tap Me</Text>
      </Pressable>
    </View>
  );
}

// 6. StyleSheet validates styles and keeps layout code cleanly separated
const styles = StyleSheet.create({
  container: {
    flex: 1,                     // Fill 100% of the available screen height
    backgroundColor: '#F8FAFC',
    alignItems: 'center',        // Center horizontally (cross axis)
    justifyContent: 'center',    // Center vertically (main axis)
    padding: 24,
  },
  badge: {
    fontSize: 12,
    fontWeight: '700',
    letterSpacing: 1.5,
    color: '#2563EB',
    backgroundColor: '#DBEAFE',
    paddingHorizontal: 12,
    paddingVertical: 4,
    borderRadius: 999,
    marginBottom: 12,
  },
  title: {
    fontSize: 28,
    fontWeight: '800',
    color: '#0F172A',
    marginBottom: 8,
  },
  subtitle: {
    fontSize: 16,
    color: '#475569',
    marginBottom: 24,
    textAlign: 'center',
  },
  button: {
    backgroundColor: '#2563EB',
    paddingHorizontal: 32,
    paddingVertical: 14,
    borderRadius: 12,
  },
  buttonPressed: {
    opacity: 0.8,
    transform: [{ scale: 0.97 }],
  },
  buttonText: {
    color: '#FFFFFF',
    fontSize: 16,
    fontWeight: '700',
  },
});
```

**What just happened?**
- You imported **native primitives** (`View`, `Text`, `Pressable`) instead of HTML tags.
- You used `useState(0)` to store dynamic data that survives re-renders.
- You passed a *function* to `Pressable`'s `style` prop so the button subtly shrinks (`scale: 0.97`) and dims while a finger is touching it.
- You used **unitless numbers** (`fontSize: 28`, `padding: 24`), which represent density-independent points (`pt` on iOS, `dp` on Android).

---

## Module 2: Core Foundations — Components, Flexbox, Styling & State

### 2.1 Web HTML vs. React Native Primitives

If you know web development, this mental mapping saves hours of confusion:

| Web (HTML) | React Native | Key Difference |
| :--- | :--- | :--- |
| `<div>`, `<section>`, `<main>` | `<View>` | Always `display: flex`, `flexDirection: 'column'`. Cannot hold raw text. |
| `<p>`, `<h1>`, `<span>` | `<Text>` | Required for all text. Styles inherit only from parent `<Text>` to child `<Text>`. |
| `<button>` | `<Pressable>` | Modern touch primitive with `pressed` state, `hitSlop`, and long-press support. |
| `<img>` | `<Image>` | Remote URLs **must** have explicit `width` & `height`. |
| `<div style="overflow:auto">` | `<ScrollView>` | Mounts **all** children at once. Use for short, bounded content. |
| Virtualized list library | `<FlatList>` | Built-in virtualization: only mounts visible rows + small buffer. |
| `<input type="text">` | `<TextInput>` | Uses `onChangeText` (gives string directly) instead of `event.target.value`. |

### 2.2 The Big Six Core Components

#### 1. `View` — The Universal Box
`View` is a rectangular container for layout, backgrounds, borders, shadows, and grouping other views.

#### 2. `Text` — Every Visible Character
Forgetting `<Text>` is the #1 beginner error (`Text strings must be rendered within a <Text> component`). You can nest `<Text>` inside `<Text>` to style one word differently:
```tsx
<Text style={{ fontSize: 16, color: '#334155' }}>
  Total due: <Text style={{ fontWeight: '700', color: '#0F172A' }}>$42.00</Text>
</Text>
```

#### 3. `Pressable` — Better Than Legacy Touchables
Prefer `Pressable` over `TouchableOpacity` or `Button` because it supports pressed-state styling, Android ripple effects, and `hitSlop` (expanding the invisible touch target for accessibility):
```tsx
<Pressable
  onPress={() => console.log('Pressed!')}
  onLongPress={() => console.log('Long pressed!')}
  hitSlop={12} // Adds 12pt extra touch area on all 4 sides
  android_ripple={{ color: '#DBEAFE' }}
  style={({ pressed }) => ({
    padding: 12,
    borderRadius: 10,
    backgroundColor: pressed ? '#1D4ED8' : '#2563EB',
  })}
>
  <Text style={{ color: '#fff', fontWeight: '600' }}>Save</Text>
</Pressable>
```

#### 4. `Image` — Local vs. Remote Assets
```tsx
// Local asset: bundler knows its dimensions automatically
<Image source={require('./assets/logo.png')} style={{ width: 80, height: 80 }} />

// Remote asset: MUST specify width and height or nothing renders!
<Image
  source={{ uri: 'https://picsum.photos/400/300' }}
  style={{ width: '100%', height: 200, borderRadius: 12 }}
  resizeMode="cover"
/>
```

#### 5. `ScrollView` vs. `FlatList` — Crucial Performance Rule
- Use **`ScrollView`** when you have a small, fixed number of items (e.g., a settings screen or login form).
- Use **`FlatList`** when rendering a dynamic array of data (e.g., products, messages, news feed). It **recycles/unmounts** off-screen rows so memory stays flat whether you have 20 items or 20,000.

```tsx
import React from 'react';
import { FlatList, StyleSheet, Text, View } from 'react-native';

interface Contact {
  id: string;
  name: string;
  role: string;
}

const CONTACTS: Contact[] = [
  { id: '1', name: 'Amina Patel', role: 'Mobile Engineer' },
  { id: '2', name: 'Liam O’Connor', role: 'Product Designer' },
  { id: '3', name: 'Kenji Sato', role: 'Backend Architect' },
];

export function ContactList() {
  return (
    <FlatList
      data={CONTACTS}
      keyExtractor={(item) => item.id}
      contentContainerStyle={styles.listContent}
      ItemSeparatorComponent={() => <View style={styles.separator} />}
      ListEmptyComponent={
        <Text style={styles.empty}>No contacts found.</Text>
      }
      renderItem={({ item }) => (
        <View style={styles.row}>
          <Text style={styles.name}>{item.name}</Text>
          <Text style={styles.role}>{item.role}</Text>
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  listContent: { padding: 16 },
  row: { backgroundColor: '#FFFFFF', padding: 16, borderRadius: 12 },
  name: { fontSize: 16, fontWeight: '700', color: '#0F172A' },
  role: { fontSize: 14, color: '#64748B', marginTop: 2 },
  separator: { height: 10 },
  empty: { textAlign: 'center', color: '#64748B', marginTop: 40 },
});
```

### 2.3 `StyleSheet.create` & Styling Rules on Mobile

React Native styling looks like CSS, but uses **JavaScript objects with camelCase properties**:
- `background-color` → `backgroundColor`
- `font-size` → `fontSize`
- `border-radius` → `borderRadius`
- **No cascading inheritance** except `<Text>` → `<Text>`. Setting `color: 'white'` on a `<View>` does **not** make child `<Text>` white.
- **No CSS shorthand** like `border: '1px solid red'` or `margin: '10px 20px'`. Instead use `borderWidth: 1, borderColor: 'red'`, `marginVertical: 10, marginHorizontal: 20`.
- **Single-property shadows differ:** iOS uses `shadowColor`, `shadowOffset`, `shadowOpacity`, `shadowRadius`; Android uses `elevation`.

### 2.4 Flexbox on Mobile (The Column-First World)

This is the single biggest surprise for web developers: **On the web, default `flexDirection` is `'row'`. In React Native, default `flexDirection` is `'column'`.**

```text
flexDirection: 'column' (DEFAULT)         flexDirection: 'row'
┌───────────────────────────┐             ┌───────────────────────────┐
│   justifyContent (main)   │             │  alignItems (cross)       │
│            │              │             │            │              │
│   ┌────────▼────────┐     │             │  ┌─────┐ ┌─▼───┐ ┌─────┐  │
│   │      Box 1      │     │             │  │ B 1 │ │ B 2 │ │ B 3 │  │
│   └─────────────────┘     │             │  └─────┘ └─────┘ └─────┘  │
│   ┌─────────────────┐     │             │                           │
│   │      Box 2      │     │             │  ──────► justifyContent   │
│   └─────────────────┘     │             │         (main axis)       │
│   ──► alignItems (cross)  │             └───────────────────────────┘
└───────────────────────────┘
```

**Three golden Flexbox rules:**
1. **`flex: 1`** on a container tells it to expand and claim remaining space along its parent's main axis.
2. **Sibling proportions:** If two siblings have `flex: 1` and `flex: 2`, they split available space **1/3 and 2/3**.
3. **Scrollable containers:** Put padding on `contentContainerStyle` (not `style`) for `ScrollView` and `FlatList`, or content will clip awkwardly while scrolling.

### 2.5 Props, State & Unidirectional Data Flow

Data in React Native flows **downward via props**, and user events bubble **upward via callback functions**:

```tsx
interface StatCardProps {
  label: string;
  value: number;
  onIncrement: () => void;
}

function StatCard({ label, value, onIncrement }: StatCardProps) {
  return (
    <View style={{ padding: 16, backgroundColor: '#FFF', borderRadius: 12 }}>
      <Text style={{ color: '#64748B', fontSize: 13 }}>{label}</Text>
      <Text style={{ color: '#0F172A', fontSize: 28, fontWeight: '800' }}>{value}</Text>
      <Pressable onPress={onIncrement} style={{ marginTop: 8 }}>
        <Text style={{ color: '#2563EB', fontWeight: '600' }}>+ Add 1</Text>
      </Pressable>
    </View>
  );
}
```

### 2.6 Platform-Specific Styling & Safe Areas

Modern phones have notches, Dynamic Islands, and bottom home indicator bars. Always wrap top-level screens in `SafeAreaProvider` + `SafeAreaView` from `react-native-safe-area-context`:

```tsx
import { Platform, StyleSheet } from 'react-native';

const cardShadow = StyleSheet.create({
  card: {
    backgroundColor: '#FFFFFF',
    borderRadius: 14,
    padding: 16,
    ...Platform.select({
      ios: {
        shadowColor: '#0F172A',
        shadowOffset: { width: 0, height: 4 },
        shadowOpacity: 0.08,
        shadowRadius: 12,
      },
      android: {
        elevation: 4,
      },
    }),
  },
});
```

---
## Module 3: Intermediate Builder Level — Navigation, Data, Storage & Device APIs

### 3.1 React Navigation: Stack, Tab & Drawer

Real mobile apps have multiple screens organized like decks of cards (**Stack**), persistent bottom switching (**Tab**), or slide-out side menus (**Drawer**). The industry-standard library is **React Navigation** (Expo Router also builds directly on top of it).

```text
Tab Navigator (Bottom Bar)
 ├── Home Tab ──► Native Stack Navigator
 │                 ├── FeedScreen
 │                 └── ArticleDetailScreen (params: { articleId: string })
 ├── Search Tab ──► SearchScreen
 └── Profile Tab ──► Drawer Navigator (optional)
                      ├── AccountScreen
                      └── SettingsScreen
```

Install the core packages:
```bash
npx expo install @react-navigation/native @react-navigation/native-stack @react-navigation/bottom-tabs react-native-screens react-native-safe-area-context
```

Here is a complete, type-safe Stack + Tab setup:

```tsx
import React from 'react';
import { Button, Text, View } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator, NativeStackScreenProps } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

// 1. Define every route and its required parameters
type HomeStackParamList = {
  List: undefined;
  Details: { itemId: string; title: string };
};

const Stack = createNativeStackNavigator<HomeStackParamList>();
const Tab = createBottomTabNavigator();

function ListScreen({ navigation }: NativeStackScreenProps<HomeStackParamList, 'List'>) {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center', gap: 12 }}>
      <Text style={{ fontSize: 20, fontWeight: '700' }}>Home List</Text>
      <Button
        title="Open Item #42"
        onPress={() => navigation.navigate('Details', { itemId: '42', title: 'Wireless Headphones' })}
      />
    </View>
  );
}

function DetailsScreen({ route, navigation }: NativeStackScreenProps<HomeStackParamList, 'Details'>) {
  const { itemId, title } = route.params;
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center', gap: 12 }}>
      <Text style={{ fontSize: 22, fontWeight: '700' }}>{title}</Text>
      <Text style={{ color: '#64748B' }}>ID: {itemId}</Text>
      <Button title="Go Back" onPress={() => navigation.goBack()} />
    </View>
  );
}

function HomeStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen name="List" component={ListScreen} options={{ title: 'Explore' }} />
      <Stack.Screen
        name="Details"
        component={DetailsScreen}
        options={({ route }) => ({ title: route.params.title })}
      />
    </Stack.Navigator>
  );
}

function SettingsScreen() {
  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      <Text style={{ fontSize: 18 }}>Settings</Text>
    </View>
  );
}

export default function AppNavigator() {
  return (
    <NavigationContainer>
      <Tab.Navigator screenOptions={{ headerShown: false }}>
        <Tab.Screen name="HomeTab" component={HomeStack} options={{ title: 'Home' }} />
        <Tab.Screen name="SettingsTab" component={SettingsScreen} options={{ title: 'Settings' }} />
      </Tab.Navigator>
    </NavigationContainer>
  );
}
```

> **Drawer Navigator tip:** Add `@react-navigation/drawer`, `react-native-gesture-handler`, and `react-native-reanimated` when your app has 6+ secondary sections (admin dashboards, workspace switchers, etc.).

### 3.2 Forms, `TextInput` & Keyboard Handling

On mobile, the software keyboard covers the bottom **40–50% of the screen**. Always handle three things:
1. Wrap forms in `KeyboardAvoidingView` (using `behavior={Platform.OS === 'ios' ? 'padding' : 'height'}`).
2. Set `keyboardShouldPersistTaps="handled"` on `ScrollView` so tapping a Submit button works on the first tap instead of only dismissing the keyboard.
3. Use `returnKeyType="next"` and `autoCapitalize="none"` for emails.

```tsx
import React, { useState } from 'react';
import {
  KeyboardAvoidingView,
  Platform,
  Pressable,
  ScrollView,
  StyleSheet,
  Text,
  TextInput,
} from 'react-native';

export function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState<string | null>(null);

  const handleSubmit = () => {
    if (!email.includes('@')) {
      setError('Please enter a valid email address.');
      return;
    }
    if (password.length < 6) {
      setError('Password must be at least 6 characters.');
      return;
    }
    setError(null);
    console.log('Submitting login for:', email);
  };

  return (
    <KeyboardAvoidingView
      style={{ flex: 1 }}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <ScrollView
        contentContainerStyle={styles.container}
        keyboardShouldPersistTaps="handled"
      >
        <Text style={styles.heading}>Sign In</Text>
        <TextInput
          style={styles.input}
          placeholder="you@example.com"
          value={email}
          onChangeText={setEmail}
          keyboardType="email-address"
          autoCapitalize="none"
          autoComplete="email"
        />
        <TextInput
          style={styles.input}
          placeholder="Password"
          value={password}
          onChangeText={setPassword}
          secureTextEntry
        />
        {error && <Text style={styles.error}>{error}</Text>}
        <Pressable style={styles.btn} onPress={handleSubmit}>
          <Text style={styles.btnText}>Continue</Text>
        </Pressable>
      </ScrollView>
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  container: { flexGrow: 1, justifyContent: 'center', padding: 24, gap: 12 },
  heading: { fontSize: 28, fontWeight: '800', marginBottom: 8 },
  input: {
    borderWidth: 1,
    borderColor: '#CBD5E1',
    borderRadius: 10,
    paddingHorizontal: 14,
    paddingVertical: 12,
    fontSize: 16,
    backgroundColor: '#FFFFFF',
  },
  error: { color: '#DC2626', fontSize: 14 },
  btn: { backgroundColor: '#2563EB', paddingVertical: 14, borderRadius: 10, alignItems: 'center' },
  btnText: { color: '#FFFFFF', fontSize: 16, fontWeight: '700' },
});
```

### 3.3 Talking to APIs Safely (`fetch`, Loading/Error States, `AbortController`)

Never forget the **three states of async data**: `loading`, `error`, and `data`. Also cancel in-flight requests if the user leaves the screen before the network responds:

```tsx
import { useEffect, useState } from 'react';

export function useFetchJson<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      try {
        setLoading(true);
        setError(null);
        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const json = (await res.json()) as T;
        setData(json);
      } catch (err) {
        if ((err as Error).name !== 'AbortError') {
          setError((err as Error).message);
        }
      } finally {
        setLoading(false);
      }
    }

    load();
    return () => controller.abort(); // Cleanup on unmount or URL change
  }, [url]);

  return { data, loading, error };
}
```

> **Production tip:** Once your app grows beyond a few endpoints, adopt **TanStack Query (`@tanstack/react-query`)** for automatic caching, background refetching, retries, and optimistic updates.

### 3.4 Local Persistence: `AsyncStorage` vs. `MMKV`

| Feature | `AsyncStorage` | `react-native-mmkv` |
| :--- | :--- | :--- |
| API style | Asynchronous (`await getItem`) | **Synchronous** (`storage.getString`) |
| Speed | Good for small settings | **~30× faster** (C++ / JSI memory-mapped file) |
| Encryption | No (use `expo-secure-store` for tokens!) | Optional built-in AES encryption |
| Works in Expo Go? | Yes | Requires Dev Client / Custom Build |

> **Security rule:** Never store JWT access tokens, refresh tokens, or passwords in plain `AsyncStorage` or unencrypted MMKV. Use **`expo-secure-store`** (backed by iOS Keychain and Android Keystore).

```tsx
import AsyncStorage from '@react-native-async-storage/async-storage';

export async function saveTheme(theme: 'light' | 'dark') {
  await AsyncStorage.setItem('@app_theme', theme);
}

export async function loadTheme(): Promise<'light' | 'dark'> {
  const value = await AsyncStorage.getItem('@app_theme');
  return value === 'dark' ? 'dark' : 'light';
}
```

### 3.5 Permissions, Camera, Maps & Push Notifications

Mobile operating systems protect sensitive hardware behind **runtime permissions**. Always follow the 3-step UX pattern:
1. Check existing permission status.
2. Explain *why* you need it before triggering the OS dialog (users permanently deny mysterious prompts).
3. Handle the denied case gracefully with a button to open app Settings (`Linking.openSettings()`).

```tsx
// Camera example with expo-camera
import { CameraView, useCameraPermissions } from 'expo-camera';
import { Button, Text, View } from 'react-native';

export function QuickScanner() {
  const [permission, requestPermission] = useCameraPermissions();

  if (!permission) return <View />;
  if (!permission.granted) {
    return (
      <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center', padding: 24 }}>
        <Text style={{ textAlign: 'center', marginBottom: 12 }}>
          We need camera access to scan QR codes.
        </Text>
        <Button title="Grant Permission" onPress={requestPermission} />
      </View>
    );
  }
  return <CameraView style={{ flex: 1 }} facing="back" />;
}
```

- **Maps (`react-native-maps`):** Render `<MapView initialRegion={...}>` with `<Marker>` pins and request foreground location via `expo-location`.
- **Push Notifications (`expo-notifications`):** Request notification permission, get the Expo/FCM/APNs push token, send it to your backend, and register foreground + tap-response listeners inside `useEffect`.

---

## Module 4: Advanced Mastery — Architecture, 60fps Motion, Performance & Shipping

### 4.1 The New Architecture: JSI, Fabric, TurboModules & Hermes

For years, React Native used an **asynchronous JSON Bridge**: every single touch, scroll, or native call had to be serialized into a JSON string, queued, sent across threads, and parsed. Rapid scrolling or complex animations could cause frame drops ("jank").

The **New Architecture** (enabled by default in modern React Native) removes the JSON bridge completely:

```text
LEGACY ARCHITECTURE
[ JS Thread (React) ] ──JSON string queue──► [ Bridge ] ──► [ Native UI / Modules ]

NEW ARCHITECTURE
[ JS Thread (Hermes) ] ◄═══ JSI (Direct C++ references) ═══► [ Fabric UI Renderer ]
                                                         └──► [ TurboModules (Lazy) ]
```

- **Hermes:** A fast, mobile-optimized JS engine that pre-compiles JavaScript into **bytecode** at build time — dramatically lowering app startup time and memory usage.
- **JSI (JavaScript Interface):** Allows JavaScript to hold direct C++ `HostObject` references to native functions. Zero JSON serialization; calls can be synchronous when needed.
- **Fabric:** The modern UI rendering engine supporting React 18+ concurrent rendering, synchronous layout measurement, and better cross-platform consistency.
- **TurboModules:** Native modules (Camera, Bluetooth, FileSystem) that are **lazily loaded** only when actually called, speeding up cold start.
- **Codegen:** Automatically generates strongly-typed C++/Obj-C/Java glue code from your TypeScript specs so JS and Native stay in lockstep.

### 4.2 Animations & Gestures: Reanimated & Gesture Handler

Running animations on the **JS thread** stutters whenever JS is busy fetching data or rendering lists. **React Native Reanimated** compiles small animation functions ("worklets") that run directly on the **UI thread at a locked 60–120 fps**.

```tsx
import React from 'react';
import { StyleSheet, View } from 'react-native';
import Animated, {
  useAnimatedStyle,
  useSharedValue,
  withSpring,
} from 'react-native-reanimated';
import { Gesture, GestureDetector, GestureHandlerRootView } from 'react-native-gesture-handler';

export function DraggableBall() {
  const offsetX = useSharedValue(0);
  const offsetY = useSharedValue(0);

  const pan = Gesture.Pan()
    .onChange((event) => {
      offsetX.value += event.changeX;
      offsetY.value += event.changeY;
    })
    .onEnd(() => {
      // Snap back with physics on the UI thread
      offsetX.value = withSpring(0);
      offsetY.value = withSpring(0);
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ translateX: offsetX.value }, { translateY: offsetY.value }],
  }));

  return (
    <GestureHandlerRootView style={styles.screen}>
      <GestureDetector gesture={pan}>
        <Animated.View style={[styles.ball, animatedStyle]} />
      </GestureDetector>
    </GestureHandlerRootView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, justifyContent: 'center', alignItems: 'center' },
  ball: { width: 84, height: 84, borderRadius: 42, backgroundColor: '#2563EB' },
});
```

### 4.3 Rendering Lists at Scale: `FlatList` Tuning vs. `FlashList`

When a list has thousands of complex cards with images:
1. **`FlatList` essentials:**
   - Extract each row into a `React.memo` component.
   - Always provide a stable `keyExtractor`.
   - Provide `getItemLayout` if rows have a fixed height so scroll-to-index is instant.
   - Avoid inline anonymous functions inside heavy `renderItem` trees.
2. **`@shopify/flash-list`:** Instead of unmounting and destroying native views off-screen, `FlashList` **recycles existing native views** (just like iOS `UICollectionView` and Android `RecyclerView`), delivering up to **5× smoother FPS** on low-end Android phones. Provide `estimatedItemSize={80}` (or automatic sizing in v2).

### 4.4 Offline-First Architecture & Sync Queues

Mobile users ride subways and lose signal constantly. An **offline-first** app treats local storage as the *source of truth* for the UI:

```text
User creates expense ──► 1. Write immediately to local DB/MMKV (UI updates in 1ms!)
                     ──► 2. Push operation to Sync Queue (status: 'pending')
                     ──► 3. When NetInfo reports online:
                            Flush queue to REST API ──► Mark 'synced'
                            (On HTTP 409 conflict: apply Last-Write-Wins or prompt user)
```

Key building blocks:
- `@react-native-community/netinfo` to detect connectivity changes.
- Unique client-generated UUIDs (`id`) so retries are **idempotent** (no duplicate server records).
- Exponential backoff (`1s → 2s → 4s → 8s`) for failed sync attempts.

### 4.5 Deep Linking & Universal Links

Deep linking lets a URL open a specific screen inside your app:
- **Custom scheme:** `myapp://product/42` (works locally; doesn't fall back to web if app isn't installed).
- **Universal Links (iOS) / App Links (Android):** `https://myapp.com/product/42` (verified via `apple-app-site-association` and `assetlinks.json` hosted on your domain).

In React Navigation, pass a `linking` config to `<NavigationContainer>`:
```tsx
const linking = {
  prefixes: ['myapp://', 'https://myapp.com'],
  config: {
    screens: {
      HomeTab: {
        screens: {
          List: 'products',
          Details: 'products/:itemId',
        },
      },
      SettingsTab: 'settings',
    },
  },
};
```

### 4.6 Native Modules & When to Drop Down to Swift/Kotlin

You rarely need to write native code from scratch, but when you do (e.g., proprietary Bluetooth SDK, custom AR/metal shader, or specialized audio DSP):
- Prefer **Expo Modules API** — clean Swift & Kotlin DSL that automatically exposes typed functions and events to TypeScript.
- Wrap third-party native SDK tweaks inside **Config Plugins** so you never lose your changes when regenerating `ios/` and `android/`.

### 4.7 Expo CNG, EAS Build & App Store / Google Play Release

Modern Expo uses **CNG (Continuous Native Generation)**: you treat `ios/` and `android/` as **generated artifacts** (like `dist/`), driven by `app.json` and `eas.json`. Run `npx expo prebuild --clean` whenever native config changes.

```bash
# 1. Install EAS CLI & log in
npm install -g eas-cli
eas login

# 2. Configure build profiles (development, preview, production)
eas build:configure

# 3. Build for TestFlight / Internal Testing or Production Stores
eas build --platform ios --profile production
eas build --platform android --profile production

# 4. Submit directly to Apple App Store Connect & Google Play Console
eas submit --platform all --profile production
```

For tiny JS/asset bug fixes that don't change native code, use **EAS Update** to ship over-the-air (OTA) patches safely to users within minutes.

---
## Module 5: 3 Progressive Mini-Projects (Complete Runnable Code)

### Project 1: Daily Habit Counter (Beginner)
**Goal:** Practice `View`, `Text`, `Pressable`, `FlatList`, `StyleSheet`, and immutable state updates.

```tsx
import React, { useState } from 'react';
import { FlatList, Pressable, SafeAreaView, StyleSheet, Text, View } from 'react-native';

interface Habit {
  id: string;
  name: string;
  count: number;
  goal: number;
}

const INITIAL_HABITS: Habit[] = [
  { id: '1', name: 'Drink Water (cups)', count: 2, goal: 8 },
  { id: '2', name: 'Read Pages', count: 10, goal: 20 },
  { id: '3', name: 'Stretch Breaks', count: 1, goal: 4 },
];

export default function HabitCounterApp() {
  const [habits, setHabits] = useState<Habit[]>(INITIAL_HABITS);

  const adjust = (id: string, delta: number) => {
    setHabits((prev) =>
      prev.map((h) =>
        h.id === id ? { ...h, count: Math.max(0, h.count + delta) } : h
      )
    );
  };

  const completed = habits.filter((h) => h.count >= h.goal).length;

  return (
    <SafeAreaView style={styles.screen}>
      <View style={styles.header}>
        <Text style={styles.title}>Daily Habits</Text>
        <Text style={styles.summary}>
          {completed} of {habits.length} goals completed today
        </Text>
      </View>

      <FlatList
        data={habits}
        keyExtractor={(item) => item.id}
        contentContainerStyle={{ padding: 16, gap: 12 }}
        renderItem={({ item }) => {
          const done = item.count >= item.goal;
          const pct = Math.min(100, Math.round((item.count / item.goal) * 100));
          return (
            <View style={[styles.card, done && styles.cardDone]}>
              <View style={{ flex: 1 }}>
                <Text style={styles.habitName}>{item.name}</Text>
                <Text style={styles.habitMeta}>
                  {item.count} / {item.goal} ({pct}%)
                </Text>
                <View style={styles.track}>
                  <View style={[styles.fill, { width: `${pct}%`, backgroundColor: done ? '#16A34A' : '#2563EB' }]} />
                </View>
              </View>
              <View style={styles.controls}>
                <Pressable style={styles.ctrlBtn} onPress={() => adjust(item.id, -1)}>
                  <Text style={styles.ctrlText}>−</Text>
                </Pressable>
                <Pressable style={[styles.ctrlBtn, styles.ctrlAdd]} onPress={() => adjust(item.id, 1)}>
                  <Text style={[styles.ctrlText, { color: '#FFF' }]}>+</Text>
                </Pressable>
              </View>
            </View>
          );
        }}
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: '#F1F5F9' },
  header: { padding: 20, paddingBottom: 8 },
  title: { fontSize: 28, fontWeight: '800', color: '#0F172A' },
  summary: { fontSize: 14, color: '#64748B', marginTop: 4 },
  card: {
    flexDirection: 'row',
    alignItems: 'center',
    backgroundColor: '#FFFFFF',
    padding: 16,
    borderRadius: 14,
    gap: 12,
    borderWidth: 1,
    borderColor: '#E2E8F0',
  },
  cardDone: { borderColor: '#86EFAC', backgroundColor: '#F0FDF4' },
  habitName: { fontSize: 16, fontWeight: '700', color: '#0F172A' },
  habitMeta: { fontSize: 13, color: '#475569', marginTop: 2 },
  track: { height: 6, backgroundColor: '#E2E8F0', borderRadius: 99, marginTop: 8, overflow: 'hidden' },
  fill: { height: '100%', borderRadius: 99 },
  controls: { flexDirection: 'row', gap: 8 },
  ctrlBtn: {
    width: 38,
    height: 38,
    borderRadius: 10,
    backgroundColor: '#E2E8F0',
    alignItems: 'center',
    justifyContent: 'center',
  },
  ctrlAdd: { backgroundColor: '#2563EB' },
  ctrlText: { fontSize: 20, fontWeight: '700', color: '#0F172A' },
});
```

### Project 2: Weather & Saved Cities App (Intermediate)
**Goal:** Combine `fetch` (Open-Meteo free API, no key required!), `AsyncStorage`, `ActivityIndicator`, and pull-to-refresh.

```tsx
import React, { useEffect, useState } from 'react';
import {
  ActivityIndicator,
  FlatList,
  Pressable,
  SafeAreaView,
  StyleSheet,
  Text,
  View,
} from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface City {
  name: string;
  lat: number;
  lon: number;
}

const CITIES: City[] = [
  { name: 'London', lat: 51.5072, lon: -0.1276 },
  { name: 'Tokyo', lat: 35.6762, lon: 139.6503 },
  { name: 'New York', lat: 40.7128, lon: -74.006 },
  { name: 'Mumbai', lat: 19.076, lon: 72.8777 },
];

export default function WeatherApp() {
  const [selected, setSelected] = useState<City>(CITIES[0]);
  const [temp, setTemp] = useState<number | null>(null);
  const [wind, setWind] = useState<number | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    AsyncStorage.getItem('@last_city').then((saved) => {
      const found = CITIES.find((c) => c.name === saved);
      if (found) setSelected(found);
    });
  }, []);

  useEffect(() => {
    const controller = new AbortController();
    async function loadWeather() {
      try {
        setLoading(true);
        setError(null);
        const url = `https://api.open-meteo.com/v1/forecast?latitude=${selected.lat}&longitude=${selected.lon}&current_weather=true`;
        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error('Weather service unavailable');
        const json = await res.json();
        setTemp(json.current_weather.temperature);
        setWind(json.current_weather.windspeed);
        await AsyncStorage.setItem('@last_city', selected.name);
      } catch (e) {
        if ((e as Error).name !== 'AbortError') setError((e as Error).message);
      } finally {
        setLoading(false);
      }
    }
    loadWeather();
    return () => controller.abort();
  }, [selected]);

  return (
    <SafeAreaView style={styles.screen}>
      <Text style={styles.heading}>Saved Cities</Text>
      <FlatList
        horizontal
        data={CITIES}
        keyExtractor={(c) => c.name}
        showsHorizontalScrollIndicator={false}
        contentContainerStyle={{ gap: 10, paddingHorizontal: 16 }}
        renderItem={({ item }) => (
          <Pressable
            onPress={() => setSelected(item)}
            style={[styles.chip, item.name === selected.name && styles.chipActive]}
          >
            <Text style={[styles.chipText, item.name === selected.name && { color: '#FFF' }]}>
              {item.name}
            </Text>
          </Pressable>
        )}
      />

      <View style={styles.card}>
        <Text style={styles.city}>{selected.name}</Text>
        {loading && <ActivityIndicator size="large" color="#2563EB" style={{ marginVertical: 20 }} />}
        {error && <Text style={styles.err}>{error}</Text>}
        {!loading && !error && temp !== null && (
          <>
            <Text style={styles.temp}>{temp}°C</Text>
            <Text style={styles.wind}>Wind: {wind} km/h</Text>
          </>
        )}
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: '#F8FAFC', paddingTop: 16 },
  heading: { fontSize: 24, fontWeight: '800', marginHorizontal: 16, marginBottom: 12 },
  chip: { paddingHorizontal: 16, paddingVertical: 10, borderRadius: 999, backgroundColor: '#E2E8F0' },
  chipActive: { backgroundColor: '#2563EB' },
  chipText: { fontWeight: '600', color: '#0F172A' },
  card: {
    margin: 16,
    padding: 28,
    backgroundColor: '#FFFFFF',
    borderRadius: 20,
    alignItems: 'center',
    elevation: 2,
  },
  city: { fontSize: 22, fontWeight: '700', color: '#334155' },
  temp: { fontSize: 56, fontWeight: '800', color: '#0F172A', marginVertical: 8 },
  wind: { fontSize: 16, color: '#64748B' },
  err: { color: '#DC2626', marginTop: 12 },
});
```

### Project 3: Offline-Ready Expense Tracker (Advanced)
**Goal:** Build an optimistic local-first ledger with a pending sync queue, total summary, and form validation.

```tsx
import React, { useEffect, useMemo, useState } from 'react';
import {
  FlatList,
  Pressable,
  SafeAreaView,
  StyleSheet,
  Text,
  TextInput,
  View,
} from 'react-native';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface Expense {
  id: string;
  label: string;
  amount: number;
  synced: boolean;
  createdAt: string;
}

const STORAGE_KEY = '@offline_expenses_v1';

export default function OfflineExpenseTracker() {
  const [expenses, setExpenses] = useState<Expense[]>([]);
  const [label, setLabel] = useState('');
  const [amountText, setAmountText] = useState('');

  useEffect(() => {
    AsyncStorage.getItem(STORAGE_KEY).then((raw) => {
      if (raw) setExpenses(JSON.parse(raw));
    });
  }, []);

  const persist = async (next: Expense[]) => {
    setExpenses(next);
    await AsyncStorage.setItem(STORAGE_KEY, JSON.stringify(next));
  };

  const addExpense = async () => {
    const amount = parseFloat(amountText);
    if (!label.trim() || Number.isNaN(amount) || amount <= 0) return;
    const item: Expense = {
      id: `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
      label: label.trim(),
      amount,
      synced: false, // Queued for backend sync when online
      createdAt: new Date().toLocaleTimeString(),
    };
    await persist([item, ...expenses]);
    setLabel('');
    setAmountText('');
  };

  const flushSyncQueue = async () => {
    // Replace this simulated delay with your real POST /api/expenses batch call
    await new Promise((r) => setTimeout(r, 400));
    await persist(expenses.map((e) => ({ ...e, synced: true })));
  };

  const total = useMemo(() => expenses.reduce((sum, e) => sum + e.amount, 0), [expenses]);
  const pendingCount = useMemo(() => expenses.filter((e) => !e.synced).length, [expenses]);

  return (
    <SafeAreaView style={styles.screen}>
      <View style={styles.banner}>
        <Text style={styles.total}>${total.toFixed(2)}</Text>
        <Text style={styles.sub}>{pendingCount} pending sync</Text>
        {pendingCount > 0 && (
          <Pressable style={styles.syncBtn} onPress={flushSyncQueue}>
            <Text style={{ color: '#FFF', fontWeight: '700' }}>Sync Now</Text>
          </Pressable>
        )}
      </View>

      <View style={styles.form}>
        <TextInput style={[styles.input, { flex: 2 }]} placeholder="Coffee, Taxi..." value={label} onChangeText={setLabel} />
        <TextInput style={[styles.input, { flex: 1 }]} placeholder="$0.00" keyboardType="decimal-pad" value={amountText} onChangeText={setAmountText} />
        <Pressable style={styles.addBtn} onPress={addExpense}>
          <Text style={{ color: '#FFF', fontWeight: '700' }}>Add</Text>
        </Pressable>
      </View>

      <FlatList
        data={expenses}
        keyExtractor={(e) => e.id}
        contentContainerStyle={{ padding: 16, gap: 10 }}
        renderItem={({ item }) => (
          <View style={styles.row}>
            <View>
              <Text style={styles.rowLabel}>{item.label}</Text>
              <Text style={styles.rowMeta}>
                {item.createdAt} • {item.synced ? 'Synced' : 'Pending Sync'}
              </Text>
            </View>
            <Text style={styles.rowAmt}>−${item.amount.toFixed(2)}</Text>
          </View>
        )}
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: '#F8FAFC' },
  banner: { backgroundColor: '#0F172A', padding: 24, alignItems: 'center' },
  total: { fontSize: 38, fontWeight: '800', color: '#FFFFFF' },
  sub: { color: '#94A3B8', marginTop: 4 },
  syncBtn: { marginTop: 12, backgroundColor: '#16A34A', paddingHorizontal: 18, paddingVertical: 8, borderRadius: 8 },
  form: { flexDirection: 'row', padding: 16, gap: 8 },
  input: { backgroundColor: '#FFF', borderWidth: 1, borderColor: '#CBD5E1', borderRadius: 10, paddingHorizontal: 12, paddingVertical: 10 },
  addBtn: { backgroundColor: '#2563EB', paddingHorizontal: 18, justifyContent: 'center', borderRadius: 10 },
  row: { flexDirection: 'row', justifyContent: 'space-between', alignItems: 'center', backgroundColor: '#FFF', padding: 14, borderRadius: 12 },
  rowLabel: { fontSize: 16, fontWeight: '700', color: '#0F172A' },
  rowMeta: { fontSize: 12, color: '#64748B', marginTop: 2 },
  rowAmt: { fontSize: 16, fontWeight: '800', color: '#DC2626' },
});
```

---

## Module 6: 10 Practice Exercises WITH Complete Solutions

### Exercise 1: Fix the Raw Text Crash
**Task:** Why does `<View>Welcome!</View>` crash on iOS/Android? Fix it.
**Solution:** All text must be wrapped inside `<Text>`:
```tsx
<View><Text>Welcome!</Text></View>
```

### Exercise 2: Three-Column Equal Width Footer
**Task:** Build a horizontal bar with 3 equal buttons (`Home`, `Search`, `Profile`) spanning the full screen width.
**Solution:**
```tsx
<View style={{ flexDirection: 'row', width: '100%' }}>
  {['Home', 'Search', 'Profile'].map((label) => (
    <Pressable key={label} style={{ flex: 1, alignItems: 'center', paddingVertical: 14 }}>
      <Text>{label}</Text>
    </Pressable>
  ))}
</View>
```

### Exercise 3: Remote Avatar with Fallback Border
**Task:** Render a circular 64×64 remote avatar image.
**Solution:** `borderRadius` must be half of `width`/`height`:
```tsx
<Image
  source={{ uri: 'https://picsum.photos/128' }}
  style={{ width: 64, height: 64, borderRadius: 32, borderWidth: 2, borderColor: '#2563EB' }}
/>
```

### Exercise 4: Character Counter Input
**Task:** Build a bio `TextInput` capped at 120 characters showing `X / 120`.
**Solution:**
```tsx
const [bio, setBio] = useState('');
return (
  <View>
    <TextInput value={bio} onChangeText={setBio} maxLength={120} multiline placeholder="Write bio..." />
    <Text style={{ textAlign: 'right', color: '#64748B' }}>{bio.length} / 120</Text>
  </View>
);
```

### Exercise 5: Pull-to-Refresh `FlatList`
**Task:** Add `refreshing` and `onRefresh` to a `FlatList`.
**Solution:**
```tsx
const [refreshing, setRefreshing] = useState(false);
const onRefresh = async () => {
  setRefreshing(true);
  await reloadData();
  setRefreshing(false);
};
<FlatList data={items} refreshing={refreshing} onRefresh={onRefresh} renderItem={renderItem} />
```

### Exercise 6: Typed Navigation Param Helper
**Task:** Define TypeScript params for `UserProfile` accepting `{ userId: number; isAdmin?: boolean }`.
**Solution:**
```tsx
type RootStackParamList = {
  Home: undefined;
  UserProfile: { userId: number; isAdmin?: boolean };
};
```

### Exercise 7: Debounced Search Hook
**Task:** Write a `useDebouncedValue` hook so an API isn't called on every keystroke.
**Solution:**
```tsx
function useDebouncedValue<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(id);
  }, [value, delayMs]);
  return debounced;
}
```

### Exercise 8: Platform-Specific Header Padding
**Task:** Add `12` top padding on iOS and `24` on Android cleanly.
**Solution:**
```tsx
const headerStyle = { paddingTop: Platform.select({ ios: 12, android: 24, default: 16 }) };
```

### Exercise 9: Memoized `FlatList` Row
**Task:** Prevent re-rendering every row when unrelated parent state changes.
**Solution:**
```tsx
const TodoRow = React.memo(({ title, onToggle }: { title: string; onToggle: () => void }) => (
  <Pressable onPress={onToggle}><Text>{title}</Text></Pressable>
));
```

### Exercise 10: Safe Storage JSON Helper
**Task:** Write `readJson<T>(key)` returning `null` if missing or corrupted.
**Solution:**
```tsx
async function readJson<T>(key: string): Promise<T | null> {
  try {
    const raw = await AsyncStorage.getItem(key);
    return raw ? (JSON.parse(raw) as T) : null;
  } catch {
    return null;
  }
}
```

---

## Module 7: Common Beginner Mistakes & Self-Assessment Mastery Checklist

### Top 8 Beginner Mistakes (and How to Avoid Them)
1. **Putting raw text inside `<View>`** → Always wrap visible text in `<Text>`.
2. **Expecting `flexDirection: 'row'` by default** → RN defaults to `'column'`.
3. **Forgetting `width` & `height` on remote `<Image>`** → Remote images collapse to `0×0`.
4. **Nesting `<FlatList>` inside `<ScrollView>`** → Breaks virtualization and triggers warnings; use `ListHeaderComponent` / `ListFooterComponent` instead.
5. **Storing tokens in `AsyncStorage`** → Use `expo-secure-store` (Keychain/Keystore).
6. **Ignoring safe areas** → Text hides under the iOS Dynamic Island or Android nav bar.
7. **Mutating state directly (`items.push(x)`)** → Always create a new array (`[...items, x]`).
8. **Testing only on an iOS Simulator** → Always test on a **real mid-range Android device** to catch layout, keyboard, and frame-rate issues early.

### Self-Assessment Mastery Checklist
Check off each skill only when you can build it **without copying code**:
- [ ] Create and run a TypeScript Expo app on a physical device or simulator.
- [ ] Lay out any screen with Flexbox (`column`/`row`, `justifyContent`, `alignItems`, `flex`).
- [ ] Build virtualized lists with `FlatList` (`keyExtractor`, separators, empty state, pull-to-refresh).
- [ ] Wire Stack + Tab navigation with strictly typed route parameters.
- [ ] Handle forms cleanly with `KeyboardAvoidingView` and inline validation.
- [ ] Fetch remote JSON with loading, error, and `AbortController` cleanup.
- [ ] Persist preferences with `AsyncStorage`/`MMKV` and secrets with `expo-secure-store`.
- [ ] Explain JSI, Fabric, TurboModules, and Hermes in your own words.
- [ ] Build at least one UI-thread gesture/animation using Reanimated.
- [ ] Build and submit a production release using `eas build` and `eas submit`.

---
*End of React Native Learning Guide. Next recommended step: build a personal capstone app combining navigation, API fetching, offline persistence, and one Reanimated micro-interaction, then deploy it to TestFlight or Google Play Internal Testing!*
