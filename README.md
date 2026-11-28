# Campus Navigator

Campus Navigator is a full-stack campus information and navigation system for students and administrators. It provides campus search tools, classroom and faculty lookup, infrastructure maps, practical lab information, timetables, and protected administration for managing campus data.

## Features

### Student-facing features

- Search for campus divisions and related information
- Find classroom locations
- Find faculty details
- View infrastructure and campus maps
- Browse practical laboratory information
- View timetables

### Administration features

- Secure admin login
- Manage divisions
- Manage classrooms
- Manage faculty
- Manage timetables
- Upload supporting images

## Technology stack

### Frontend

- React 19
- React Router
- Bootstrap 5 and React Bootstrap
- Axios
- Framer Motion
- Lucide icons

### Backend

- Node.js
- Express
- MongoDB with Mongoose
- bcrypt
- JSON Web Token support may be used by the existing admin authentication flow
- Multer for image uploads
- CORS and dotenv

## Project structure

```text
Campus Navigator/
├── pccoer-navigator/   # React frontend
│   ├── public/
│   └── src/
└── server/             # Express and MongoDB backend
    ├── config/
    ├── models/
    ├── routes/
    ├── uploads/
    └── server.js
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB Atlas or a local MongoDB instance

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/Vaish1910-git/Campus-Navigator.git
cd Campus-Navigator
```

### 2. Configure and start the backend

```bash
cd "Campus Navigator/server"
npm install
cp .env.example .env
npm start
```

Edit `.env` before starting the server:

```env
MONGO_URI=mongodb+srv://username:password@cluster-name.mongodb.net/pccoer-navigator
PORT=5000
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=<bcrypt-password-hash>
```

Never commit real database credentials or password hashes for actual accounts. Use placeholders in documentation and keep `.env` private.

To generate a bcrypt password hash locally, Node.js can be used without installing a separate CLI:

```bash
node -e "console.log(require('bcrypt').hashSync('choose-a-strong-password', 10))"
```

The API runs at `http://localhost:5000` by default.

### 3. Start the frontend

Open a second terminal:

```bash
cd "Campus Navigator/pccoer-navigator"
npm install
npm start
```

The React development server runs at `http://localhost:3000` by default.

## Available frontend scripts

Inside `Campus Navigator/pccoer-navigator`:

- `npm start` starts the development server
- `npm test` starts the test runner
- `npm run build` creates a production build

## Available backend scripts

Inside `Campus Navigator/server`:

- `npm start` starts the server with Node.js
- `npm run dev` starts the server with nodemon

## API areas

The backend exposes routes for divisions, classrooms, faculties, timetables, labs, infrastructure, image uploads, and admin operations. The main route groups are:

- `/api/division`
- `/api/classroom`
- `/api/timetable`
- `/api/labs`
- `/api/faculty`
- `/api/findfaculty`
- `/api/infrastructure`
- `/api/image`
- `/api/admin`

Use `Campus Navigator/server/server.js` as the route registration reference.

## Development notes

- Keep secrets in `.env` and do not commit them.
- The backend and frontend are separate applications and must be run in separate terminals.
- Uploaded files are stored in `Campus Navigator/server/uploads`.
- Frontend API URLs may need updating when the backend is deployed to another host.

## License

No license has been added to this repository. Add a license before redistributing or using the project for production purposes.
