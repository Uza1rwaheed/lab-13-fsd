# Lab 13 — Study Planner

CS-301L: React Hooks, Custom Hooks and Context API.

## Requirements
- Node.js and npm
- Modern browser

## Run the project
```bash
npm install
npm run dev
```
Open the URL printed by Vite.

## Build and lint
```bash
npm run build
npm run lint
```

## Reducer check
```bash
node scripts/reducer-check.js
```

## Component tree
```text
App
├── ThemeProvider
│   └── ToastProvider
│       └── TasksProvider
│           └── App
│               ├── OnlineBanner
│               ├── ThemeToggle
│               ├── ClockSection
│               │   └── ClockWidget
│               ├── TaskStats
│               ├── TaskForm
│               ├── TaskList
│               │   └── TaskItem (React.memo)
│               ├── TaskExplorer
│               └── BackToTop
```

## Hooks table

| Hook | File | Purpose |
|---|---|---|
| useState | ClockWidget, TaskForm, TaskItem, TaskExplorer, BackToTop | Local component state |
| useEffect | ClockWidget, BackToTop, App, providers, custom hooks | Side effects and cleanup |
| useRef | TaskForm, ToastProvider | Store DOM reference, click count and timer IDs without rerender |
| useMemo | TaskExplorer, TaskStats, providers | Cache derived values/context values |
| useReducer | TasksProvider | Manage task actions centrally |
| useCallback | TaskForm, TaskItem, ToastProvider, useLocalStorage | Keep callbacks stable |
| useContext | tasksContext, themeContext, toastContext | Read shared context |
| useLocalStorage | App, ThemeProvider | Persist state as JSON |
| useDebounce | App | Delay search value updates |
| useOnlineStatus | OnlineBanner | Track online/offline state |
| useKeyPress | TaskForm | Focus input when N is pressed |
| useWindowSize | App | Track browser dimensions |

## Task 2 explanations

The task input uses `useRef` to focus the input when the page opens and after a task is added. The Add click count is also kept in a ref because changing it does not need to update the UI. `TaskExplorer` creates its 5,000 demo tasks once at module level and filters/sorts them inside `useMemo`. The console message `filtering...` appears only when search, priority or sort changes; toggling the unrelated preview background does not rerun the memo calculation.

## Task 4 custom hook explanations

- `useLocalStorage(key, initial)` reads and writes JSON safely; App uses it for the remembered filter/search and ThemeProvider uses it for theme.
- `useDebounce(value, delay)` delays a changing value; App uses it to show the Searching... state.
- `useOnlineStatus()` tracks browser connectivity and cleans up its event listeners; OnlineBanner uses it.
- `useKeyPress(key, handler)` registers and removes a keyboard listener; TaskForm uses it so pressing N focuses the new-task input.
- `useWindowSize()` tracks window dimensions and removes its resize listener; App displays the current dimensions.

## Task 5 explanation

TaskItem is wrapped in `React.memo`. Its task object and event handlers remain stable when unrelated state such as the theme changes. Theme, tasks and toast context values are memoized. ToastProvider stores timeout IDs in a ref and clears them on unmount. In React DevTools, enabling Highlight updates and toggling only the theme should not highlight TaskItem rows.

## Reflection questions

### 1. Why can Hooks not be called inside conditions or loops?
React relies on Hooks being called in the same order on every render. Conditions and loops can change that order, causing React to associate state with the wrong Hook.

### 2. What is the cleanup function of useEffect, and when does it run?
Cleanup runs before an effect runs again and when its component unmounts. Without clearing an interval, a clock can keep running after it is hidden and create duplicate timers.

### 3. What is the difference between useRef and useState?
useState stores values that affect the UI and causes a render when updated. useRef stores a value between renders without causing a render, so it is useful for DOM nodes, timer IDs and counters used only outside the UI.

### 4. When are useMemo and useCallback not worth using?
They are not useful for every small calculation or function because memoization adds complexity and overhead. React.memo may still rerender if a prop is a new object/function reference or if the component's own state or consumed context changes.

### 5. When do you prefer useReducer to useState? Why must a reducer be pure?
useReducer is useful when state has several related updates and actions. A reducer must be pure so the same state and action always produce the same result without changing the old state or causing side effects.

### 6. What is prop drilling, and how does Context solve it?
Prop drilling means passing data through many components that do not need it. Context lets descendants read shared data directly. Context consumers rerender when the provided value changes; memoizing the value and separating contexts can reduce unnecessary updates.

## Screenshots
Save task screenshots in `screenshots/`. Include clock and cleanup console, back-to-top, document title, useMemo console, task stats, edit form, persistence after reload, reducer check, debounce, offline banner, localStorage values, theme, toast and React DevTools highlight experiment.
