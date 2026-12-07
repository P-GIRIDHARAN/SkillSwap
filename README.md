# SkillSwap

SkillSwap is a React-based skill exchange platform prototype that helps users share what they know and learn what they do not. Users can browse skills, create a profile, find potential skill exchanges, view a personal dashboard, and practice a match conversation through a chat interface.

> This repository is currently a frontend prototype. Authentication, profiles, matches, and messages use in-memory mock state and have not yet been connected to a backend or database.

## Features

- Landing page with featured skill categories
- Skill browsing page for future search and filtering
- Login and sign-up forms with simulated authentication
- Personal dashboard showing skills being learned and taught
- Profile setup for a bio, teaching skills, and learning skills
- User profile view with profile details and skill tags
- Skill matching with a list of mock matches
- In-app messaging interface for sending messages to selected matches
- Responsive layout built with React components and inline styles

## Tech Stack

- React 19
- Vite 7
- React Router DOM 7
- Redux Toolkit
- React Redux
- ESLint

## Getting Started

### Prerequisites

- Node.js 20.19 or newer
- npm

### Installation

```bash
git clone <repository-url>
cd SkillSwap-main
npm install
```

### Run the Development Server

```bash
npm run dev
```

Open the local URL displayed by Vite, usually `http://localhost:5173`.

### Create a Production Build

```bash
npm run build
npm run preview
```

### Run Lint Checks

```bash
npm run lint
```

## Available Pages

| Route | Description |
| --- | --- |
| `/` | Landing page and featured skills |
| `/browse` | Skill browsing interface |
| `/login` | Login form |
| `/signup` | Account creation form |
| `/dashboard` | Learning and teaching overview |
| `/profile` | User profile |
| `/create-profile` | Bio and skill setup form |
| `/find-matches` | Match list and mock chat interface |

The routes are defined in `src/App.jsx`. Protected routes are currently accessible during frontend development and may be restored behind authentication when a real backend is added.

## Project Structure

```text
SkillSwap-main/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Header.jsx
│   │   └── ProtectedRoute.jsx
│   ├── pages/
│   │   ├── BrowseSkillsPage.jsx
│   │   ├── CreateProfilePage.jsx
│   │   ├── DashboardPage.jsx
│   │   ├── FindMatchesPage.jsx
│   │   ├── HomePage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── ProfilePage.jsx
│   │   └── SignUpPage.jsx
│   ├── store/
│   │   └── authSlice.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
└── vite.config.js
```

## Current Data and Authentication Behavior

- Redux Toolkit stores only a boolean `isAuthenticated` state.
- Login and sign-up dispatch the `login` action locally.
- Logout resets the Redux authentication state.
- Logout and page refresh use in-memory state, so authentication is not persisted.
- Match cards and messages are hard-coded mock data.
- Profile, dashboard, and skill changes are not persisted.
- The protected route wrapper currently renders child routes without authentication checks.

## Future Improvements

- Connect authentication to a backend API
- Add persistent user profiles and skill records
- Implement real skill search and filtering
- Add a matching algorithm based on complementary teaching and learning skills
- Add persistent private conversations
- Add database-backed dashboards and notifications
- Restore protected route authorization
- Add automated tests and form validation

## Contributing

1. Create a feature branch.
2. Make focused changes.
3. Run `npm run lint` and `npm run build`.
4. Open a pull request with a clear description of your changes.
