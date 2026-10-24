# Job House · recruitment platform prototype

A MERN application with separate recruiter and applicant workflows. The source includes account authentication, company/job management, applications, and a React interface.

**Status:** retained as a legacy prototype and archived after the October 2026 repository review. It is available for reading and local experimentation; it is not a maintained hiring service.

## Architecture

- [Express backend](backend): MongoDB/Mongoose models, cookie/JWT authentication, upload utilities, and user/company/job/application routes.
- [React frontend](frontend): Vite, React Router, Redux Toolkit, and Tailwind UI components.

## Local development

Install dependencies separately:

```bash
cd backend
npm install
npm run dev
```

In a second terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Configure an untracked backend environment with `MONGO_URI`, a unique `SECRET_KEY`, and an optional `PORT` (default 3000). Uploads need your own Cloudinary configuration. The backend's development CORS origin is http://localhost:5173; make sure the frontend API configuration and backend port agree.

Use a disposable database and sample accounts. The backend test script is a placeholder; this README does not claim a passing automated test suite or production hardening.
