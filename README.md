# TalentSwap — Complete Frontend Development Documentation

### MVP Frontend Guide for Beginner-to-Intermediate Teams

> **Who is this for?** A startup frontend team building TalentSwap from scratch. This document tells you what to build, how to build it, what tools to use, and in what order — written in plain English.

---

## Table of Contents

1. [Project Understanding (Frontend View)](#1-project-understanding-frontend-view)
2. [Recommended Frontend Tech Stack](#2-recommended-frontend-tech-stack)
3. [Frontend Architecture](#3-frontend-architecture)
4. [Complete Frontend Flow](#4-complete-frontend-flow)
5. [Frontend Development Roadmap](#5-frontend-development-roadmap)
6. [UI/UX Design System](#6-uiux-design-system)
7. [Folder Structure](#7-folder-structure)
8. [Component Planning](#8-component-planning)
9. [State Management](#9-state-management)
10. [API Integration Flow](#10-api-integration-flow)
11. [Tools & Software Required](#11-tools--software-required)
12. [Frontend Team Workflow](#12-frontend-team-workflow)
13. [Frontend Timeline](#13-frontend-timeline)
14. [Common Mistakes & Best Practices](#14-common-mistakes--best-practices)
15. [Final Frontend Action Plan](#15-final-frontend-action-plan)

---

## 1. Project Understanding (Frontend View)

### What is TalentSwap?

TalentSwap is a **web platform** where people exchange skills with each other using a points system (called "SkillPoints") instead of money. Think of it like a community marketplace where a developer can teach coding and earn points, then spend those points to get guitar lessons.

### What does the frontend need to do?

The frontend is what users **see and interact with**. Your job as a frontend team is to build screens, forms, dashboards, and real-time features that:

- Let users register, log in, and manage their profile
- Let users list the skills they offer and skills they want to learn
- Show AI-powered match suggestions (results from the backend)
- Handle a points wallet (show balance, transaction history)
- Display gamification (badges, levels, leaderboards)
- Enable in-app messaging and video/voice calls
- Show a community board for posts and events
- Provide a user dashboard with analytics

### User Roles

| Role                | What they can do                                                          |
| ------------------- | ------------------------------------------------------------------------- |
| **Guest**           | Browse public pages, see how TalentSwap works                             |
| **Registered User** | Full platform access — post skills, match, exchange, chat                 |
| **Verified User**   | Has uploaded credentials and received a Verified badge; higher visibility |
| **Moderator**       | Can review disputes, approve/reject credential documents                  |
| **Admin**           | Full platform control — users, analytics, settings                        |

### Main Pages (Screens) Needed

| #   | Page               | Description                                                  |
| --- | ------------------ | ------------------------------------------------------------ |
| 1   | Landing Page       | Public home — explains the platform, CTA to sign up          |
| 2   | Register / Login   | Auth forms with social login (Google, LinkedIn)              |
| 3   | Onboarding Wizard  | Multi-step: add skills offered, skills wanted, availability  |
| 4   | Dashboard (Home)   | Personalised hub — matches, recent activity, points balance  |
| 5   | Discover / Match   | AI match suggestions, browseable profiles with filters       |
| 6   | User Profile       | Public profile — skills, ratings, portfolio, verified badge  |
| 7   | My Profile         | Editable version of the user's own profile                   |
| 8   | Points Wallet      | Balance, transaction history, earn/spend logs                |
| 9   | Transaction Flow   | Initiate exchange, escrow confirmation, dual-completion flag |
| 10  | Messaging          | Real-time 1-on-1 chat threads                                |
| 11  | Video/Voice Call   | In-app calling screen with controls                          |
| 12  | Community Board    | Post skill requests, offers, announcements                   |
| 13  | Gamification Hub   | Badges, level progress, streaks, leaderboard                 |
| 14  | Credential Upload  | Document upload + verification status tracker                |
| 15  | Dispute Resolution | Report issue, submit evidence, track status                  |
| 16  | Notifications      | Bell icon + notification centre (in-app + push)              |
| 17  | Admin Dashboard    | Platform stats, user management, moderation queues           |
| 18  | Settings           | Account, privacy, notification preferences                   |

### How Users Will Interact

A typical user journey looks like this:

```
Opens app → Lands on public homepage
  → Clicks "Join for Free" → Fills registration form
  → Completes onboarding wizard (lists skills)
  → Lands on Dashboard → Sees match suggestions
  → Clicks a match → Views their public profile
  → Clicks "Request Exchange" → Confirms points to escrow
  → Chats via in-app messaging to agree on session details
  → Joins video call → Session happens
  → Both users click "Mark as Complete"
  → Points released → Rating prompt appears
  → Earns a badge → Sees level-up animation
  → Returns to Dashboard for next exchange
```

---

## 2. Recommended Frontend Tech Stack

### The Core Stack (Must Use)

---

#### Framework: Next.js 14 (React)

**What is it?** Next.js is a framework built on top of React that adds features like server-side rendering (SSR), file-based routing, and performance optimisations out of the box.

**Why for TalentSwap?**

- Public profile pages need to be found by Google (SEO) → SSR handles this
- Dashboard pages need interactivity → React handles this
- The App Router makes routing simple and powerful
- Built-in image optimisation helps performance

**Difficulty:** ⭐⭐⭐ (Moderate — if you know React basics, you can learn Next.js quickly)

**Alternatives:** Remix, Vite + React (simpler but no SSR), Nuxt.js (Vue-based)

---

#### Language: TypeScript

**What is it?** TypeScript is JavaScript with types. You define what kind of data a variable holds, and your code editor will warn you if you make a mistake.

**Why for TalentSwap?**

- Catches bugs before they happen
- Makes code easier to understand for the whole team
- Works perfectly with Next.js

**Difficulty:** ⭐⭐ (Moderate — you can start with basic types and learn as you go)

> **Beginner tip:** Don't be afraid of TypeScript. Start simple. Use `string`, `number`, `boolean`, and basic interfaces. You don't need to be an expert on day one.

---

#### Styling: Tailwind CSS

**What is it?** A utility-first CSS framework where you style elements by adding class names directly in your HTML/JSX. No separate CSS files needed.

**Why for TalentSwap?**

- Speeds up development enormously
- Keeps design consistent across the team
- Built-in responsive design system
- Small final CSS bundle

**Difficulty:** ⭐⭐ (Easy once you learn the naming pattern)

**Example:**

```jsx
// Instead of writing separate CSS, you write:
<button className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">
  Request Exchange
</button>
```

**Alternatives:** CSS Modules, Styled Components, Emotion

---

#### UI Components: shadcn/ui

**What is it?** A collection of pre-built, accessible UI components (buttons, modals, dropdowns, date pickers) that you copy into your project and customise. It is NOT installed as a package — you own the code.

**Why for TalentSwap?**

- Beautiful components that work with Tailwind
- Fully accessible (screen reader friendly)
- You can change anything because you own the code
- Saves weeks of building modals, dropdowns, and forms from scratch

**Difficulty:** ⭐ (Very easy to use — just copy and paste)

---

#### State Management: Zustand + TanStack Query

**What is it?**

- **Zustand**: Stores global app state (logged-in user, notification count, theme). Tiny and simple.
- **TanStack Query**: Manages data fetched from the API (profiles, skill listings, transactions). Handles loading states, caching, and re-fetching automatically.

**Why both?**

- Zustand = "What does the app currently know?" (auth user, UI state)
- TanStack Query = "What data did we get from the server?" (lists, profiles)
- They do different jobs — using both keeps things clean

**Difficulty:**

- Zustand: ⭐ (Very easy)
- TanStack Query: ⭐⭐ (Easy after initial setup)

---

#### Forms: React Hook Form + Zod

**What is it?**

- **React Hook Form**: A library for building forms that doesn't cause performance issues. Normal React forms re-render on every keystroke — React Hook Form doesn't.
- **Zod**: A validation library. You define what valid data looks like, and it checks for you.

**Why for TalentSwap?** TalentSwap has complex forms (registration wizard, skill editor, transaction confirmation). React Hook Form + Zod makes these fast and reliable.

**Difficulty:** ⭐⭐ (Moderate — gets easier with practice)

---

#### Real-Time: Socket.io Client

**What is it?** The client-side library that connects to the backend's WebSocket server for real-time features like chat messages and notifications.

**Why for TalentSwap?** Chat and live notifications require a persistent connection — Socket.io handles this cleanly.

---

### Optional Technologies

| Technology          | What it does                       | Use when                                         |
| ------------------- | ---------------------------------- | ------------------------------------------------ |
| **Framer Motion**   | Animations and transitions         | Adding badge unlock animations, page transitions |
| **React Hot Toast** | Simple toast notifications         | Quick success/error messages                     |
| **date-fns**        | Date formatting utility            | Showing "3 days ago", formatting timestamps      |
| **Recharts**        | Charts and graphs                  | Admin analytics dashboard                        |
| **next-pwa**        | PWA (install on mobile homescreen) | After MVP is stable                              |
| **Agora Web SDK**   | Video/voice calling                | In-app call screens                              |
| **React Dropzone**  | File upload UI                     | Credential document upload                       |

### Technologies to Avoid (For Beginners)

| Technology                    | Why to Avoid                                 |
| ----------------------------- | -------------------------------------------- |
| Redux (vanilla)               | Too much boilerplate for this project        |
| GraphQL (Apollo)              | Adds complexity; REST is enough for MVP      |
| CSS-in-JS (Styled Components) | Conflicts with Tailwind; choose one approach |
| Formik                        | Slower than React Hook Form; outdated        |

---

## 3. Frontend Architecture

### In Simple Terms

Think of the frontend like a building:

- **Next.js** is the building's structure (floors = routes/pages)
- **React components** are the rooms (each does one specific thing)
- **Zustand** is the building's directory (global info everyone can look up)
- **TanStack Query** is the mailroom (handles all communication with the backend)
- **Tailwind CSS** is the interior design (how everything looks)

### App Structure Overview

```
Browser
  └── Next.js App
       ├── Public Routes (no login needed)
       │    ├── / (Landing)
       │    ├── /login
       │    ├── /register
       │    └── /profile/[username] (public view)
       │
       └── Protected Routes (login required)
            ├── /dashboard
            ├── /discover
            ├── /wallet
            ├── /messages
            ├── /messages/[id]
            ├── /exchange/[id]
            ├── /community
            ├── /gamification
            ├── /credentials
            ├── /notifications
            ├── /settings
            └── /admin (admin only)
```

### Component Hierarchy

```
App (layout.tsx)
  └── AuthProvider (checks if user is logged in)
       └── ThemeProvider (light/dark mode)
            └── SocketProvider (keeps WebSocket connected)
                 └── Page Components
                      └── Layout Components (Sidebar, Navbar, Footer)
                           └── Feature Components (MatchCard, WalletWidget)
                                └── UI Components (Button, Avatar, Modal)
```

### Data Flow (Simple Version)

```
User does something (clicks a button)
  → Component calls a function
    → TanStack Query sends API request to backend
      → Backend responds with data
        → TanStack Query caches the data
          → Component re-renders with new data
            → User sees the result
```

### Authentication Flow

```
User submits login form
  → POST /api/auth/login
    → Backend returns: { accessToken, user }
      → Store accessToken in memory (NOT localStorage)
        → Store user data in Zustand store
          → Redirect to /dashboard
            → All future API calls include the access token in headers
```

> **Important:** Never store JWT tokens in localStorage. Store access tokens in memory (Zustand/React state) and refresh tokens in httpOnly cookies (the backend handles this).

### Why This Architecture is Good for Beginners

- **Next.js file-based routing** means you just create a file and you have a new page — no complex router setup
- **Zustand** has almost no setup — it just works
- **TanStack Query** handles all the hard parts of API calls (loading states, error states, caching)
- **shadcn/ui** means you don't build UI components from scratch

---

## 4. Complete Frontend Flow

### Flow 1: New User Signup

```
1. User visits talentswap.com
2. Sees Landing Page → clicks "Get Started"
3. Register page appears:
   - Fills: name, email, password
   - OR clicks "Sign in with Google"
4. Frontend sends POST /api/auth/register
5. On success → redirect to /onboarding
6. Onboarding Wizard (3 steps):
   - Step 1: "What skills do you offer?" (add multiple)
   - Step 2: "What do you want to learn?" (add multiple)
   - Step 3: "Your availability" (select days/times)
7. Frontend sends PUT /api/users/me/profile
8. Starter SkillPoints credited (shown in success screen)
9. Redirect to /dashboard
```

### Flow 2: Finding and Initiating an Exchange

```
1. User is on /dashboard
2. Sees "Suggested Matches" widget
3. Clicks a match card → /profile/[username]
4. Reviews their skills, rating, portfolio
5. Clicks "Request Exchange"
6. Modal opens:
   - Shows: skill type, duration, SkillPoints required
   - Shows current wallet balance
   - User clicks "Confirm & Lock Points"
7. Frontend sends POST /api/transactions
8. Points deducted and locked in escrow
9. Chat thread opens automatically
10. User messages the partner to arrange session time
```

### Flow 3: Running an Exchange Session

```
1. Agreed time arrives
2. User goes to Messages → opens the conversation
3. Clicks "Start Call" button
4. Video call screen opens:
   - Camera, microphone controls
   - Screen share option
   - End call button
5. Session happens
6. Call ends → both users see "Mark Exchange as Complete" prompt
7. User clicks the confirmation button
8. Frontend sends PATCH /api/transactions/[id]/confirm
9. Waiting for other user's confirmation...
10. When both confirm → points released
11. Rating prompt appears:
    - 1-5 stars
    - Optional written review
12. Frontend sends POST /api/ratings
13. Gamification engine evaluates → badge notification may appear
```

### Flow 4: Real-Time Notifications

```
Socket.io connection opens when user logs in
  ↓
User receives event: "message.new"
  → Notification bell increments
  → Toast notification appears

User receives event: "transaction.confirmed"
  → Wallet balance updates in real-time
  → Celebration animation

User receives event: "badge.awarded"
  → Badge unlock modal appears with animation
```

### Flow 5: Admin Workflow

```
Admin logs in → Redirected to /admin
  → Overview dashboard: user count, transaction volume, pending items
  → Credential Review Queue: view uploaded documents, approve/reject
  → Dispute Queue: see open disputes, review evidence, make decision
  → User Management: search users, suspend, verify, message
  → Platform Analytics: charts of activity, growth, skill categories
```

---

## 5. Frontend Development Roadmap

### Step 1: Environment Setup (Days 1-2)

Before writing any app code, set up your development environment.

```bash
# 1. Install Node.js (v20 LTS from nodejs.org)
# 2. Create your Next.js project
npx create-next-app@latest talentswap-frontend --typescript --tailwind --app

# 3. Install core dependencies
npm install zustand @tanstack/react-query @tanstack/react-query-devtools
npm install react-hook-form @hookform/resolvers zod
npm install socket.io-client
npm install axios

# 4. Install shadcn/ui
npx shadcn-ui@latest init

# 5. Install useful utilities
npm install date-fns clsx tailwind-merge
npm install react-hot-toast
```

### Step 2: Configuration (Day 2-3)

Set up your project configuration files.

- Create `.env.local` with your API URL
- Configure `tailwind.config.ts` with your design tokens
- Set up `providers.tsx` (wraps app with QueryClient, AuthProvider)
- Set up the Axios instance with base URL and token headers
- Set up the Zustand auth store

### Step 3: Design System & Shared Components (Days 3-7)

Build the "building blocks" before the actual pages.

- Set up colour palette, typography, spacing in Tailwind config
- Install the shadcn/ui components you'll need (Button, Modal, Input, etc.)
- Create your custom shared components:
  - `<Avatar />` — user profile picture with fallback initials
  - `<SkillBadge />` — pill displaying a skill name
  - `<PointsBadge />` — shows a points amount with icon
  - `<StarRating />` — displays a 1–5 star rating
  - `<LoadingSpinner />` — loading indicator
  - `<EmptyState />` — shown when a list has no items

### Step 4: Layout Components (Days 7-9)

Build the shell that wraps all authenticated pages.

- `<Sidebar />` — navigation links
- `<TopNavbar />` — notifications bell, user avatar, search
- `<MobileNav />` — bottom tab bar for mobile screens
- `<AuthLayout />` — used by login/register pages (no sidebar)
- `<DashboardLayout />` — used by all authenticated pages

### Step 5: Routing & Auth Guard (Days 9-10)

Set up all your routes and protect the ones that need login.

- Create route folders in `app/` directory
- Create `middleware.ts` to redirect unauthenticated users
- Test that `/dashboard` redirects to `/login` when not logged in
- Test that `/login` redirects to `/dashboard` when already logged in

### Step 6: Authentication Pages (Days 10-12)

Build login, register, and onboarding screens.

- `/login` — email/password form + social buttons
- `/register` — registration form with validation
- `/onboarding` — 3-step wizard

### Step 7: Core Feature Pages — Phase 1 (Days 12-25)

Build the most important user-facing pages.

| Page                  | Priority     | Notes                                            |
| --------------------- | ------------ | ------------------------------------------------ |
| `/dashboard`          | 🔴 Critical  | Match suggestions, wallet summary, activity feed |
| `/discover`           | 🔴 Critical  | Filterable list of match profiles                |
| `/profile/[username]` | 🔴 Critical  | Public user profile view                         |
| `/wallet`             | 🔴 Critical  | Balance + transaction history                    |
| `/messages`           | 🔴 Critical  | Chat list + real-time chat thread                |
| `/settings`           | 🟡 Important | Profile edit, preferences                        |

### Step 8: Transaction & Exchange Flow (Days 25-32)

- Transaction initiation modal
- Escrow confirmation screen
- "Mark as Complete" flow
- Rating + review prompt
- Transaction history page

### Step 9: Core Feature Pages — Phase 2 (Days 32-45)

| Page                    | Priority     |
| ----------------------- | ------------ |
| `/gamification`         | 🟡 Important |
| `/credentials`          | 🟡 Important |
| `/community`            | 🟡 Important |
| `/notifications`        | 🟡 Important |
| Video/voice call screen | 🟡 Important |

### Step 10: Admin Dashboard (Days 45-55)

| Section                 | Notes                            |
| ----------------------- | -------------------------------- |
| Overview stats          | Numbers + charts                 |
| User management         | Search, filter, actions          |
| Credential review queue | Document viewer + approve/reject |
| Dispute queue           | Evidence viewer + resolution     |

### Step 11: Testing (Days 55-60)

- Manual testing of all flows on desktop and mobile
- Cross-browser check (Chrome, Firefox, Safari)
- Test on real mobile device
- Fix visual bugs

### Step 12: Deployment (Days 60-65)

- Deploy to Vercel (free tier works for MVP)
- Connect your backend API URL in environment variables
- Test the deployed version

---

### What Beginners Usually Do Wrong

| Mistake                                                             | What to do instead                                       |
| ------------------------------------------------------------------- | -------------------------------------------------------- |
| Building pages before building shared components                    | Build components first — you'll reuse them everywhere    |
| Skipping TypeScript types                                           | Define types early. It saves hours of debugging later    |
| Putting everything in one giant component                           | Break components into small, single-purpose pieces       |
| Not thinking about mobile screens                                   | Test mobile layout as you build, not at the end          |
| Fetching data directly inside components with `useEffect` + `fetch` | Use TanStack Query — it handles everything automatically |
| Storing tokens in localStorage                                      | Use httpOnly cookies (backend) + memory (frontend)       |

---

## 6. UI/UX Design System

### Design Style Recommendation

TalentSwap is a **community-driven, trust-first platform** — not a cold financial app and not a chaotic social network. The visual style should feel:

- **Warm but professional** — approachable yet credible
- **Clean and spacious** — easy to navigate, not overwhelming
- **Human-centred** — real faces, real skills, real connections

Think: a blend between LinkedIn's professionalism and Duolingo's warmth.

### Colour Palette

```css
/* Primary — Teal/Green (community, growth, trust) */
--color-primary-50: #f0fdf9;
--color-primary-100: #ccfbef;
--color-primary-500: #14b8a6; /* Main brand colour */
--color-primary-600: #0d9488; /* Hover states */
--color-primary-700: #0f766e; /* Active states */

/* Accent — Amber (points, rewards, achievements) */
--color-accent-400: #fbbf24;
--color-accent-500: #f59e0b;

/* Neutral — Cool Gray (text, backgrounds) */
--color-gray-50: #f9fafb;
--color-gray-100: #f3f4f6;
--color-gray-700: #374151;
--color-gray-900: #111827;

/* Semantic */
--color-success: #10b981;
--color-warning: #f59e0b;
--color-error: #ef4444;
--color-info: #3b82f6;
```

### Typography

```css
/* Headings — Sora (modern, friendly, rounded) */
font-family: "Sora", sans-serif;

/* Body — Plus Jakarta Sans (highly readable, clean) */
font-family: "Plus Jakarta Sans", sans-serif;

/* Monospace (transaction IDs, codes) */
font-family: "JetBrains Mono", monospace;
```

Import from Google Fonts in `layout.tsx`.

### Type Scale

| Usage           | Size            | Weight |
| --------------- | --------------- | ------ |
| Hero heading    | 3rem (48px)     | 700    |
| Page title      | 1.875rem (30px) | 700    |
| Section heading | 1.25rem (20px)  | 600    |
| Body text       | 1rem (16px)     | 400    |
| Small / caption | 0.875rem (14px) | 400    |
| Tiny labels     | 0.75rem (12px)  | 500    |

### Responsive Design Strategy

Use **mobile-first** with Tailwind. Write styles for mobile first, then add `md:` and `lg:` prefixes for larger screens.

```jsx
// Mobile first example:
<div className="flex flex-col gap-4 md:flex-row md:gap-6 lg:gap-8">
  {/* Mobile: stacked. Tablet+: side by side */}
</div>
```

**Breakpoints:**

- `sm`: 640px+ (large phones)
- `md`: 768px+ (tablets)
- `lg`: 1024px+ (laptops)
- `xl`: 1280px+ (desktops)

### Design System Recommendations

- **Figma** — free, and the industry standard. Use it for wireframes before coding.
- **shadcn/ui** components align with this design system out of the box.
- Use Figma's component system to mirror your React components.

### Wireframing Process (Recommended Order)

1. Sketch rough layouts on paper or Figma (no colour — just shapes)
2. Get team feedback before adding any styling
3. Add colour, typography, real content
4. Review on mobile screen size in Figma
5. Only then start coding

---

## 7. Folder Structure

```
talentswap-frontend/
├── app/                        # Next.js App Router (all pages live here)
│   ├── (auth)/                 # Route group: public auth pages
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   └── layout.tsx          # Auth layout (no sidebar)
│   │
│   ├── (dashboard)/            # Route group: authenticated pages
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   ├── discover/
│   │   │   └── page.tsx
│   │   ├── wallet/
│   │   │   └── page.tsx
│   │   ├── messages/
│   │   │   ├── page.tsx        # Message list
│   │   │   └── [id]/
│   │   │       └── page.tsx    # Single conversation
│   │   ├── exchange/
│   │   │   └── [id]/
│   │   │       └── page.tsx    # Transaction detail
│   │   ├── gamification/
│   │   │   └── page.tsx
│   │   ├── credentials/
│   │   │   └── page.tsx
│   │   ├── community/
│   │   │   └── page.tsx
│   │   ├── settings/
│   │   │   └── page.tsx
│   │   └── layout.tsx          # Dashboard layout (with sidebar)
│   │
│   ├── (admin)/                # Route group: admin only
│   │   ├── admin/
│   │   │   ├── page.tsx
│   │   │   ├── users/
│   │   │   ├── credentials/
│   │   │   └── disputes/
│   │   └── layout.tsx
│   │
│   ├── profile/                # Public profile (no auth needed)
│   │   └── [username]/
│   │       └── page.tsx
│   │
│   ├── onboarding/
│   │   └── page.tsx
│   │
│   ├── layout.tsx              # Root layout (providers, fonts, metadata)
│   ├── page.tsx                # Landing page (/)
│   └── globals.css             # Global styles + Tailwind imports
│
├── components/                 # All React components
│   ├── ui/                     # shadcn/ui components (auto-generated)
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   ├── input.tsx
│   │   └── ...
│   │
│   ├── shared/                 # Custom reusable components
│   │   ├── Avatar.tsx
│   │   ├── SkillBadge.tsx
│   │   ├── PointsBadge.tsx
│   │   ├── StarRating.tsx
│   │   ├── LoadingSpinner.tsx
│   │   ├── EmptyState.tsx
│   │   ├── ErrorBoundary.tsx
│   │   └── PageHeader.tsx
│   │
│   ├── layout/                 # Layout components
│   │   ├── Sidebar.tsx
│   │   ├── TopNavbar.tsx
│   │   ├── MobileNav.tsx
│   │   └── NotificationBell.tsx
│   │
│   ├── auth/                   # Auth-specific components
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   └── SocialLoginButtons.tsx
│   │
│   ├── dashboard/
│   │   ├── MatchSuggestionsWidget.tsx
│   │   ├── WalletSummaryWidget.tsx
│   │   ├── ActivityFeed.tsx
│   │   └── QuickStats.tsx
│   │
│   ├── discover/
│   │   ├── MatchCard.tsx
│   │   ├── FilterPanel.tsx
│   │   └── SearchBar.tsx
│   │
│   ├── profile/
│   │   ├── ProfileHeader.tsx
│   │   ├── SkillsList.tsx
│   │   ├── ReviewsList.tsx
│   │   └── PortfolioGrid.tsx
│   │
│   ├── wallet/
│   │   ├── BalanceCard.tsx
│   │   └── TransactionTable.tsx
│   │
│   ├── messages/
│   │   ├── ConversationList.tsx
│   │   ├── MessageThread.tsx
│   │   ├── MessageBubble.tsx
│   │   └── MessageInput.tsx
│   │
│   ├── exchange/
│   │   ├── InitiateExchangeModal.tsx
│   │   ├── EscrowConfirmation.tsx
│   │   ├── CompletionFlag.tsx
│   │   └── RatingPrompt.tsx
│   │
│   ├── gamification/
│   │   ├── BadgeGrid.tsx
│   │   ├── LevelProgress.tsx
│   │   ├── Leaderboard.tsx
│   │   └── BadgeUnlockModal.tsx
│   │
│   └── admin/
│       ├── StatsOverview.tsx
│       ├── UserTable.tsx
│       ├── CredentialReviewCard.tsx
│       └── DisputeCard.tsx
│
├── hooks/                      # Custom React hooks
│   ├── useAuth.ts              # Access current user from Zustand
│   ├── useSocket.ts            # Access Socket.io connection
│   ├── useNotifications.ts     # Handle incoming notifications
│   ├── useMediaQuery.ts        # Check screen size
│   └── useDebounce.ts          # Delay search input
│
├── lib/                        # Setup and utility files
│   ├── api.ts                  # Axios instance with base URL + token header
│   ├── queryClient.ts          # TanStack Query client setup
│   ├── socket.ts               # Socket.io client setup
│   ├── utils.ts                # Helper functions (cn, formatDate, etc.)
│   └── validators/             # Zod schemas for forms
│       ├── authSchemas.ts
│       ├── profileSchemas.ts
│       └── exchangeSchemas.ts
│
├── services/                   # API call functions (one file per domain)
│   ├── authService.ts
│   ├── userService.ts
│   ├── skillService.ts
│   ├── transactionService.ts
│   ├── messageService.ts
│   ├── gamificationService.ts
│   └── adminService.ts
│
├── store/                      # Zustand global state stores
│   ├── authStore.ts            # Current user, tokens
│   ├── notificationStore.ts    # Notification count, list
│   └── uiStore.ts              # Theme, sidebar open/closed
│
├── types/                      # TypeScript type definitions
│   ├── user.ts
│   ├── skill.ts
│   ├── transaction.ts
│   ├── message.ts
│   ├── gamification.ts
│   └── api.ts                  # Generic API response types
│
├── public/                     # Static assets
│   ├── images/
│   │   ├── logo.svg
│   │   └── hero-illustration.svg
│   └── icons/
│
├── middleware.ts               # Auth protection for routes
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── .env.local                  # API URL, secrets (NEVER commit this)
```

---

## 8. Component Planning

### Smart vs Dumb Components

This is a simple but powerful concept:

| Type                      | What it does                                                 | Example                              |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------ |
| **Dumb (Presentational)** | Just displays data. Receives props. No API calls.            | `<MatchCard />`, `<SkillBadge />`    |
| **Smart (Container)**     | Fetches data, handles logic. Passes data to dumb components. | `<DiscoverPage />`, `<WalletPage />` |

**Rule of thumb:** Pages are smart. Components inside pages are mostly dumb.

### Key Reusable Components (Build These First)

```tsx
// Avatar — used on almost every page
<Avatar
  src={user.profileImage}
  name={user.name}
  size="sm" | "md" | "lg"
  showVerifiedBadge={user.isVerified}
/>

// SkillBadge — shown on profiles and match cards
<SkillBadge
  label="Web Development"
  type="offered" | "wanted"
/>

// PointsBadge — shows SkillPoints amount
<PointsBadge amount={150} variant="earned" | "spent" />

// StarRating — shows 1-5 stars
<StarRating value={4.5} readonly={true} size="sm" />

// EmptyState — when a list has nothing to show
<EmptyState
  icon={<SearchIcon />}
  title="No matches found"
  description="Try adjusting your filters"
  action={<Button>Clear Filters</Button>}
/>
```

### Component Communication

**From parent to child:** Use `props`

```tsx
<MatchCard user={matchData} onRequestExchange={() => openModal()} />
```

**From child to parent:** Use callback functions in props

```tsx
// Parent passes a function
<RatingPrompt onSubmit={(rating) => handleRatingSubmit(rating)} />
```

**Global state (Zustand):** Used when many unrelated components need the same data (e.g., the current user's name appears in the sidebar, the top navbar, and the profile dropdown — don't pass it as props through 5 layers)

**Server data (TanStack Query):** Used when components need data from the API

---

## 9. State Management

### The Two Types of State

| Type             | What it is                                              | Tool to use    |
| ---------------- | ------------------------------------------------------- | -------------- |
| **UI State**     | Is the sidebar open? Is the user logged in? What theme? | Zustand        |
| **Server State** | List of matches. User profile data. Wallet balance.     | TanStack Query |

### Zustand — Auth Store Example

```typescript
// store/authStore.ts
import { create } from "zustand";

interface AuthStore {
  user: User | null;
  accessToken: string | null;
  setUser: (user: User, token: string) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  accessToken: null,

  setUser: (user, token) => set({ user, accessToken: token }),

  logout: () => set({ user: null, accessToken: null }),
}));
```

**How to use in a component:**

```tsx
const { user, logout } = useAuthStore();
```

### TanStack Query — Fetching Data Example

```typescript
// In a component
import { useQuery } from '@tanstack/react-query'
import { getMatches } from '@/services/userService'

function DiscoverPage() {
  const { data, isLoading, isError } = useQuery({
    queryKey: ['matches'],         // Unique name for this data
    queryFn: getMatches,           // Function that fetches the data
    staleTime: 5 * 60 * 1000,      // Cache for 5 minutes
  })

  if (isLoading) return <LoadingSpinner />
  if (isError) return <ErrorMessage />

  return <MatchList matches={data} />
}
```

### What Goes Where

| Data                  | Where to store it                  |
| --------------------- | ---------------------------------- |
| Logged-in user info   | Zustand (`authStore`)              |
| Access token          | Zustand (`authStore`)              |
| Notification count    | Zustand (`notificationStore`)      |
| Sidebar open/closed   | Zustand (`uiStore`)                |
| List of skill matches | TanStack Query                     |
| User profile data     | TanStack Query                     |
| Wallet transactions   | TanStack Query                     |
| Form input values     | React Hook Form (local state)      |
| Modal open/closed     | `useState` (local component state) |

---

## 10. API Integration Flow

### Setting Up the Axios Instance

```typescript
// lib/api.ts
import axios from "axios";
import { useAuthStore } from "@/store/authStore";

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL, // e.g. http://localhost:3001/api/v1
  withCredentials: true, // Sends httpOnly cookies automatically
});

// Add access token to every request
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Handle token expiry
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Token expired — try to get a new one
      // If that fails too, log the user out
      useAuthStore.getState().logout();
      window.location.href = "/login";
    }
    return Promise.reject(error);
  },
);

export default api;
```

### Service Functions Pattern

```typescript
// services/userService.ts
import api from "@/lib/api";
import type { User, Match } from "@/types/user";

export const getMatches = async (): Promise<Match[]> => {
  const response = await api.get("/matches");
  return response.data;
};

export const getUserProfile = async (username: string): Promise<User> => {
  const response = await api.get(`/users/${username}`);
  return response.data;
};

export const updateMyProfile = async (data: Partial<User>): Promise<User> => {
  const response = await api.put("/users/me", data);
  return response.data;
};
```

### Loading and Error States

Always handle three states for every API call:

```tsx
function WalletPage() {
  const { data, isLoading, isError, error } = useQuery({
    queryKey: ["wallet"],
    queryFn: getWalletData,
  });

  // State 1: Loading
  if (isLoading) return <LoadingSpinner />;

  // State 2: Error
  if (isError)
    return (
      <EmptyState
        title="Could not load wallet"
        description={error.message}
        action={<Button onClick={() => refetch()}>Try Again</Button>}
      />
    );

  // State 3: Success
  return <WalletDisplay data={data} />;
}
```

### Mutating Data (POST, PUT, DELETE)

```typescript
// Using TanStack Query mutations
import { useMutation, useQueryClient } from '@tanstack/react-query'

function RatingPrompt({ transactionId }) {
  const queryClient = useQueryClient()

  const { mutate, isPending } = useMutation({
    mutationFn: (rating) => submitRating(transactionId, rating),
    onSuccess: () => {
      // Refresh the transaction data after rating
      queryClient.invalidateQueries({ queryKey: ['transactions'] })
      toast.success('Rating submitted!')
    },
    onError: () => {
      toast.error('Failed to submit rating. Please try again.')
    }
  })

  return (
    <Button onClick={() => mutate(5)} disabled={isPending}>
      {isPending ? 'Submitting...' : 'Submit Rating'}
    </Button>
  )
}
```

### Axios vs Fetch

Use **Axios** for this project.

| Feature                | Axios     | Fetch (built-in)    |
| ---------------------- | --------- | ------------------- |
| Automatic JSON parsing | ✅        | ❌ (need `.json()`) |
| Request interceptors   | ✅        | ❌ (manual setup)   |
| Error handling         | ✅ Better | ❌ More manual      |
| TypeScript support     | ✅        | ✅                  |
| Bundle size            | Small     | Zero (built-in)     |

For TalentSwap, Axios's interceptors are essential for token handling.

---

## 11. Tools & Software Required

### Must Install

| Tool                | Purpose                          | Download              |
| ------------------- | -------------------------------- | --------------------- |
| **Node.js v20 LTS** | Runs JavaScript on your computer | nodejs.org            |
| **VS Code**         | Code editor                      | code.visualstudio.com |
| **Git**             | Version control                  | git-scm.com           |
| **Figma**           | UI design and wireframing        | figma.com (free)      |

### VS Code Extensions (Install These)

| Extension                                  | Why                                      |
| ------------------------------------------ | ---------------------------------------- |
| **ES7+ React/Redux/React-Native snippets** | Fast component templates                 |
| **Tailwind CSS IntelliSense**              | Autocomplete for Tailwind classes        |
| **TypeScript Error Translator**            | Shows TypeScript errors in plain English |
| **Prettier**                               | Auto-formats your code on save           |
| **ESLint**                                 | Catches code quality issues              |
| **Auto Rename Tag**                        | Renames closing HTML tags automatically  |
| **GitLens**                                | See who wrote each line of code          |
| **Error Lens**                             | Shows errors inline as you type          |

### Browser Tools

| Tool                                         | Why                                |
| -------------------------------------------- | ---------------------------------- |
| **React Developer Tools** (Chrome extension) | Inspect React component state      |
| **TanStack Query Devtools**                  | See all API queries and their data |
| **Redux DevTools** (works with Zustand too)  | Inspect Zustand store              |

### Testing & Debugging

| Tool                               | Purpose                                          |
| ---------------------------------- | ------------------------------------------------ |
| **Postman**                        | Test API endpoints before connecting to frontend |
| **Chrome DevTools**                | Network tab, console, responsive mode            |
| **Lighthouse** (built into Chrome) | Check performance score                          |

### Deployment

| Tool       | Use for                            | Notes                                       |
| ---------- | ---------------------------------- | ------------------------------------------- |
| **Vercel** | Deploy the Next.js frontend        | Free tier is generous. Perfect for Next.js. |
| **GitHub** | Store code and trigger deployments | Connect to Vercel for auto-deploys          |

---

## 12. Frontend Team Workflow

### Branch Strategy

Use **Git Feature Branches**. Never code directly on `main`.

```
main                  ← production (live website)
  └── develop         ← integration branch (latest working code)
        ├── feature/login-page
        ├── feature/dashboard-matches-widget
        ├── feature/wallet-transaction-table
        └── fix/mobile-navigation-overflow
```

**Rules:**

- All new work happens on a `feature/` or `fix/` branch
- When done, open a Pull Request to `develop`
- At least one other team member reviews before merging
- `main` is only updated when releasing to production

### Daily Workflow

```
1. Pull latest changes:  git pull origin develop
2. Create your branch:   git checkout -b feature/your-feature-name
3. Write your code
4. Commit regularly:     git commit -m "feat: add match card component"
5. Push your branch:     git push origin feature/your-feature-name
6. Open a Pull Request on GitHub → request review
7. After approval → merge into develop
```

### Commit Message Format

Follow this format so the team can understand history:

```
feat: add exchange initiation modal
fix: correct wallet balance showing negative value
style: update match card hover animation
refactor: extract API calls into service files
docs: update component README
```

### Component Sharing

- All shared/reusable components go into `components/shared/`
- Before building a new component, check if one already exists
- Document complex components with a short comment block at the top
- Agree on naming conventions as a team (PascalCase for components, camelCase for functions)

### Code Review Checklist

Before approving a PR, check:

- [ ] Does it work on mobile (< 768px)?
- [ ] Are loading and error states handled?
- [ ] Is TypeScript used (no `any` types)?
- [ ] Are there no console.log statements left in?
- [ ] Does it follow the existing folder structure?
- [ ] Does it reuse existing shared components?

---

## 13. Frontend Timeline

### Week 1 — Foundation

| Days | Tasks                                                                          |
| ---- | ------------------------------------------------------------------------------ |
| 1–2  | Set up project, install dependencies, configure tools                          |
| 3–4  | Design system: Tailwind config, typography, colour tokens                      |
| 5–7  | Build shared components (Avatar, SkillBadge, LoadingSpinner, EmptyState, etc.) |

**Deliverable:** A working dev environment + component library demo page

### Week 2 — Layout & Auth

| Days  | Tasks                                                |
| ----- | ---------------------------------------------------- |
| 8–9   | Build layout components (Sidebar, Navbar, MobileNav) |
| 10–11 | Set up routing, auth guard middleware                |
| 12–14 | Build Login, Register, and Onboarding pages          |

**Deliverable:** A user can register, log in, and see an empty dashboard

### Week 3–4 — Core Pages

| Days  | Tasks                                   |
| ----- | --------------------------------------- |
| 15–18 | Dashboard page with mock data widgets   |
| 19–22 | Discover / Match page with filter panel |
| 23–25 | Public and private Profile pages        |
| 26–28 | Wallet page with transaction history    |

**Deliverable:** Main navigation between core pages working with real API data

### Week 5 — Exchange & Messaging

| Days  | Tasks                                                                    |
| ----- | ------------------------------------------------------------------------ |
| 29–32 | Real-time messaging with Socket.io                                       |
| 33–37 | Exchange initiation, escrow confirmation, completion flow, rating prompt |

**Deliverable:** Full exchange lifecycle works end to end

### Week 6–7 — Additional Features

| Days  | Tasks                                      |
| ----- | ------------------------------------------ |
| 38–41 | Gamification (badges, levels, leaderboard) |
| 42–44 | Credential upload page                     |
| 45–47 | Community board                            |
| 48–50 | Notifications centre                       |

**Deliverable:** Feature-complete MVP (minus admin)

### Week 8 — Admin & Polish

| Days  | Tasks                        |
| ----- | ---------------------------- |
| 51–55 | Admin dashboard              |
| 56–58 | Mobile responsiveness polish |
| 59–60 | Performance check, bug fixes |

**Deliverable:** Admin module complete, app is responsive

### Week 9 — Testing & Deployment

| Days  | Tasks                                      |
| ----- | ------------------------------------------ |
| 61–63 | Cross-browser testing                      |
| 64–65 | Deploy to Vercel, smoke test in production |

**Deliverable:** Live MVP deployed

---

## 14. Common Mistakes & Best Practices

### Common Beginner Mistakes

| Mistake                                         | Better Approach                                                                |
| ----------------------------------------------- | ------------------------------------------------------------------------------ |
| Giant components (500+ lines)                   | Break into smaller components. If it scrolls for too long, it needs splitting. |
| `useEffect` + `fetch` for API calls             | Use TanStack Query instead — it handles everything                             |
| Not handling loading/error states               | Every API call needs a loading skeleton AND an error message                   |
| Hardcoding API URLs                             | Use environment variables (`NEXT_PUBLIC_API_URL`)                              |
| Ignoring TypeScript errors with `// @ts-ignore` | Fix the error — it's telling you something important                           |
| Not committing frequently                       | Commit small changes often — easier to find bugs                               |
| Building desktop only                           | Design mobile first                                                            |
| Nesting components deeply in one file           | Each component gets its own file                                               |

### UI Mistakes

- **Don't use pure black (`#000`) for text** — use dark gray (`#111827`) for a softer look
- **Don't make buttons too small on mobile** — minimum 44×44px touch target
- **Don't forget empty states** — what does the page look like with no data?
- **Don't forget loading states** — show skeletons, not blank spaces
- **Don't rely only on colour to convey meaning** — add icons or text too (for accessibility)

### Performance Basics

- Use Next.js `<Image />` component — never a raw `<img>` tag
- Use dynamic imports for heavy components (video call, rich text editor):

```tsx
import dynamic from "next/dynamic";
const VideoCallScreen = dynamic(() => import("@/components/VideoCallScreen"), {
  ssr: false,
});
```

- Add `loading="lazy"` to images below the fold
- Avoid putting too much in Zustand — only global state goes there

### Clean Code Practices

- **Name things clearly:** `getUserMatches()` not `getData()`
- **One thing per function:** A function should do one thing only
- **Consistent formatting:** Use Prettier — configure it to format on save
- **No magic numbers:** Instead of `margin: 32px`, use a Tailwind class. Instead of `role === 2`, use `role === 'admin'`

---

## 15. Final Frontend Action Plan

### Day 1 — Install Everything

```bash
# 1. Install Node.js v20 LTS from nodejs.org
# 2. Install VS Code extensions (list in Section 11)
# 3. Create GitHub repo: talentswap-frontend
# 4. Create the Next.js project:
npx create-next-app@latest talentswap-frontend \
  --typescript --tailwind --app --src-dir --import-alias "@/*"

cd talentswap-frontend

# 5. Install dependencies:
npm install zustand @tanstack/react-query @tanstack/react-query-devtools
npm install react-hook-form @hookform/resolvers zod
npm install axios socket.io-client
npm install date-fns clsx tailwind-merge
npm install react-hot-toast

# 6. Set up shadcn/ui:
npx shadcn-ui@latest init
```

### Week 1 Checklist

- [ ] Project runs locally at `localhost:3000`
- [ ] Tailwind is working (test with a class like `text-red-500`)
- [ ] Fonts (Sora + Plus Jakarta Sans) added from Google Fonts
- [ ] Colour tokens added to `tailwind.config.ts`
- [ ] Basic folder structure created
- [ ] `.env.local` created with `NEXT_PUBLIC_API_URL`
- [ ] Zustand auth store created (`store/authStore.ts`)
- [ ] Axios instance created (`lib/api.ts`)
- [ ] TanStack Query client set up (`lib/queryClient.ts`)
- [ ] Providers wrapper created (`app/providers.tsx`)
- [ ] At least 5 shared components built
- [ ] Landing page looks good on desktop and mobile
- [ ] All of the above pushed to GitHub

### Design Tasks to Start First (Week 1)

1. Open Figma and create a new project called "TalentSwap UI"
2. Set up a colour styles page using the palette from Section 6
3. Wireframe the Landing Page (just boxes and text — no colour)
4. Wireframe the Dashboard Page
5. Wireframe the Match Profile Page
6. Get team feedback before adding any colour or detail

### First Frontend Modules to Build

In this exact order:

1. **Shared components** (Avatar, SkillBadge, PointsBadge, LoadingSpinner, EmptyState)
2. **Layout** (Sidebar, Navbar, MobileNav)
3. **Auth pages** (Login, Register)
4. **Dashboard** (even with fake/hardcoded data first)
5. **Discover page** (match cards)

### Your Recommended Daily Workflow

```
Morning:
  1. Pull latest code from GitHub
  2. Check what's assigned to you today
  3. Create your feature branch

During the day:
  4. Build your feature
  5. Commit small changes often
  6. Test on mobile screen size frequently

End of day:
  7. Push your branch
  8. Open a PR if the feature is done
  9. Note any blockers for the team
```

---

> **Final Note to the Team:** This documentation gives you everything you need to start. The most important thing is to **just start** — create the project, build the first shared component, and get something on screen. The biggest trap is spending too long planning and not enough time coding. Build fast, break things, fix them, and learn as you go. You've got this. 🚀

---

_Document Version: 1.0 | Based on TalentSwap Tech Specification v1.0 and Enhanced Proposal v2.0 | May 2026_
