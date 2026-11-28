# Campus Navigator Frontend

This directory contains the React frontend for Campus Navigator. It provides public campus information and navigation pages plus protected administration screens.

## Pages

- Landing page and search
- Classroom lookup
- Faculty lookup
- Campus infrastructure map
- Practical labs
- Admin login and dashboard
- Admin management for classrooms, divisions, faculty, and timetables

## Setup

Requirements:

- Node.js 18 or newer
- npm
- The Express backend running locally or remotely

Install and start:

```bash
cd "Campus Navigator/pccoer-navigator"
npm install
npm start
```

The development server is available at `http://localhost:3000` by default.

## Scripts

```bash
npm start       # Start the development server
npm test        # Run tests in watch mode
npm run build   # Create a production build
npm run eject   # Eject Create React App configuration
```

Use `npm run eject` only when necessary; it is a one-way operation.

## Backend connection

The frontend communicates with the Express API. Ensure the backend is running and verify API base URLs in the frontend source when changing hosts or ports.

## Main technologies

- React
- React Router
- Bootstrap and React Bootstrap
- Axios
- Framer Motion
- Lucide React

See the repository-level [README](../../README.md) for complete setup and project information.
