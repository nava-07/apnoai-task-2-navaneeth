# Premium React Developer Profile Card – ApnoAI Internship Task 2

A modern, responsive, and interactive personal developer profile card built as a single-file React 18 and Tailwind CSS application for **ApnoAI Web Development Internship — Task 02**.

---

## Project Overview

This project enhances the ApnoAI Task 2 starter template into a clean, minimalist developer profile card featuring glassmorphism styling, dark/light theme persistence, accessible interactive controls, and reusable React components — all without requiring `npm install` or a build step.

### Internship Details

- **Organization:** ApnoAI
- **Program:** Web Development Internship
- **Task:** Task 02 — React Profile Card
- **Developer:** Navaneeth P
- **Institution:** Sri Shakthi Institute of Engineering and Technology, Coimbatore

---

## Features

- **Single-File Architecture:** Runs directly by opening `index.html` in a browser (with internet access for React, Babel, Tailwind CSS, and Google Fonts CDNs).
- **Reusable React 18 Components:** `App`, `ProfileCard`, `Avatar`, `ThemeToggle`, `SkillBadge`, `SocialLink`, `AvailabilityBadge`, `ContactButton`, and `ToastNotification`.
- **Dark & Light Mode:** Smooth theme switching powered by React `useState` with automatic `localStorage` persistence and graceful fallback when storage is unavailable.
- **Avatar with Initials Fallback:** Loads `./profile.jpg` and falls back to an `NP` monogram if the image file is missing or fails to load.
- **Interactive Controls:**
  - **Connect / Connected** toggle button (preserving the original starter feature).
  - **Contact Me** button using `mailto:navaneeth9788@gmail.com`.
  - **Copy Email** button using the Clipboard API with an `execCommand('copy')` fallback and accessible toast notification.
  - **Expandable Skills Section** toggling additional technologies beyond the three core skills (`Java`, `React`, `JavaScript`).
- **Safe Social Link Handling:** Uses real `mailto:` link for email and configurable empty placeholders for GitHub and LinkedIn so no broken or invented URLs are used.
- **Responsive & Accessible:** Built with semantic HTML, keyboard focus indicators, ARIA attributes, `prefers-reduced-motion` support, and responsive layouts from `320px` to `1440px+`.

---

## Technologies Used

- **React 18** (via unpkg CDN)
- **Babel Standalone** (in-browser JSX compilation via unpkg CDN)
- **Tailwind CSS** (via CDN Play script)
- **HTML5 & CSS3** (custom glassmorphism, animations, and reduced-motion rules)
- **Google Fonts** (`Plus Jakarta Sans` and `Inter`)
- **Inline SVG Icons** (lightweight, zero extra icon library dependency)

---

## Installation & Running Instructions

No `npm install`, Node.js, or build tool is required.

1. Download or clone this repository.
2. *(Optional)* Place your profile photograph in the project root as `profile.jpg`. If omitted, the card automatically displays the `NP` initials fallback.
3. *(Optional)* Update the `social.github` and `social.linkedin` fields inside `PROFILE_DATA` in `index.html` with your actual profile URLs.
4. Double-click `index.html` (or open it in Google Chrome) with an active internet connection so the CDN dependencies can load.

---

## React Concepts & Learning Notes

### 1. Components
A **component** is a reusable JavaScript function that returns JSX describing a piece of UI. Instead of putting all markup in one block, this project splits the UI into focused components such as `Avatar`, `ThemeToggle`, `SkillBadge`, `SocialLink`, `AvailabilityBadge`, `ContactButton`, `ToastNotification`, `ProfileCard`, and `App`.

### 2. Props
**Props** (properties) are read-only inputs passed from a parent component into a child component—similar to function parameters. For example, `App` passes `PROFILE_DATA`, `isDark`, and `onNotify` into `ProfileCard`.

### 3. State & `useState`
**State** is dynamic data managed inside a component that triggers a UI re-render when updated. React's `useState` hook returns a pair: `[currentValue, setterFunction]`.

Examples in this project:
- `const [isDark, setIsDark] = useState(readSavedTheme);` — controls dark/light theme.
- `const [isConnected, setIsConnected] = useState(false);` — toggles the Connect button.
- `const [showMoreSkills, setShowMoreSkills] = useState(false);` — expands or collapses additional skills.
- `const [hasError, setHasError] = useState(false);` — switches `Avatar` to the initials fallback if `./profile.jpg` cannot load.
- `const [toastMessage, setToastMessage] = useState("");` — displays temporary notification messages.

### 4. Event Handling
Event handlers respond to user actions such as clicks or image load errors—for example, `onClick={onToggle}` on `ThemeToggle`, `onClick={handleCopyEmail}` on the Copy Email button, and `onError={() => setHasError(true)}` on the avatar `<img>`.

### 5. Conditional Rendering
Conditional rendering decides what JSX to display based on state or props:
- `isDark ? <SunIcon /> : <MoonIcon />` switches the theme icon.
- `!hasError && src ? <img ... /> : <div>{initials}</div>` switches between the profile photo and the `NP` fallback.
- `{showMoreSkills && <div id="more-skills-panel">...</div>}` renders extra skills only when expanded.
- `if (!message) return null;` hides `ToastNotification` when there is no active message.

### 6. How the Theme Toggle Updates the UI
1. Clicking `ThemeToggle` calls `handleToggleTheme` inside `App`.
2. `setIsDark((prev) => !prev)` flips the boolean state.
3. React re-renders `App` and passes the new `isDark` prop to `ProfileCard` and its children.
4. A `useEffect` hook persists the new choice to `localStorage` inside a `try/catch` block and updates `document.documentElement.style.colorScheme`.
5. Conditional Tailwind and CSS classes smoothly transition the background, glass card, borders, and text colors.

---

## Debugging Exercise: `useState` vs `usestate`

A common beginner mistake in React is mistyping the case-sensitive hook name `useState` as `usestate`:

```jsx
// Incorrect (typo in capitalization)
const { usestate } = React;
const [isDark, setIsDark] = usestate(true);
```

- **Expected Error:** `TypeError: usestate is not a function` (or `ReferenceError: usestate is not defined` if destructuring wasn't used).
- **Root Cause:** JavaScript and React exports are case-sensitive. The React object exports `useState` (camelCase), so `React.usestate` evaluates to `undefined`. Calling `undefined(...)` throws a `TypeError` at runtime and prevents the component tree from mounting.
- **Correct Solution:** Restore the exact camelCase spelling:
  ```jsx
  const { useState } = React;
  const [isDark, setIsDark] = useState(true);
  ```

> *Note: This debugging example is documented conceptually. If required for internship submission, you can reproduce it locally in Chrome DevTools Console and restore `useState` afterward.*

---

## Folder Structure

```text
apnoai-task-2-Navaneeth/
├── index.html                  # Main single-file React 18 + Tailwind CSS app
├── profile-card-starter (1).html # Original starter file preserved for reference
├── profile.jpg                 # Optional profile photograph (add your image here)
├── README.md                   # Project documentation
└── screenshots/                # Optional folder for submission screenshots
```

---

## Screenshots

*Screenshots have not been captured yet. After opening `index.html` in Chrome, you can add dark mode, light mode, and mobile viewport screenshots to the `screenshots/` folder and link them here.*

---

## Author

- **Name:** Navaneeth P
- **Role:** Web Development Intern at ApnoAI
- **Education:** B.E. Computer Science and Engineering — Sri Shakthi Institute of Engineering and Technology
- **Location:** Coimbatore, Tamil Nadu, India
- **Email:** [navaneeth9788@gmail.com](mailto:navaneeth9788@gmail.com)
