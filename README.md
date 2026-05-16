# Ethara AI

Ethara AI is a full-stack project management app built with React, Express, and MongoDB. It covers the core workflow for small teams: authentication, role-based access, project tracking, task assignment, and dashboard-level visibility.

This repository contains both apps:

- `frontend/` - Vite + React client
- `backend/` - Express + MongoDB API

## What the app does

- User signup and login
- JWT-based authentication
- Admin and member roles
- Project creation and member management
- Task creation, assignment, and status updates
- Dashboard summary data for active work

## Tech stack

- Frontend: React, React Router, Axios, Tailwind CSS, Vite
- Backend: Node.js, Express
- Database: MongoDB with Mongoose
- Auth: JWT + bcrypt

## Project structure

```text
backend/
  server.js
  src/
    app.js
    config/
    controllers/
    middleware/
    models/
    routes/
    utils/

frontend/
  src/
    components/
    context/
    pages/
    services/
```

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/Ronakyadav960/Ethara_AI.git
cd Ethara_AI
```

### 2. Configure the backend

Create `backend/.env` with:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/ethara_pm
JWT_SECRET=replace_with_a_strong_secret
CLIENT_URL=http://localhost:5173
ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

Install dependencies and run the API:

```bash
cd backend
npm install
npm run dev
```

Backend default URL:

```text
http://localhost:5000
```

Health check:

```text
http://localhost:5000/api/health
```

### 3. Configure the frontend

Create `frontend/.env` with:

```env
VITE_API_URL=http://localhost:5000/api
```

Install dependencies and run the frontend:

```bash
cd frontend
npm install
npm run dev
```

Frontend default URL:

```text
http://localhost:5173
```

## Role behavior

- `Admin` can create, update, and delete projects
- `Admin` can manage project members
- `Admin` can create, assign, update, and delete tasks
- `Member` can view assigned work
- `Member` can update the status of their own tasks

Public signup creates `Member` users. If you need an admin account for testing, update a user record manually in MongoDB.

## API routes

### Auth

- `POST /api/auth/signup`
- `POST /api/auth/login`

### Projects

- `GET /api/projects`
- `GET /api/projects/:id`
- `POST /api/projects`
- `PUT /api/projects/:id`
- `DELETE /api/projects/:id`
- `POST /api/projects/:id/members`
- `DELETE /api/projects/:id/members/:memberId`

### Tasks

- `GET /api/tasks`
- `POST /api/tasks`
- `PUT /api/tasks/:id`
- `DELETE /api/tasks/:id`

### Dashboard

- `GET /api/dashboard`

### Users

- `GET /api/users`

## Deployment

### Backend on Render

Use these settings for the backend service:

- Root Directory: `backend`
- Build Command: `npm install`
- Start Command: `npm start`

Set these environment variables in Render:

```env
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_strong_secret
CLIENT_URL=https://your-frontend-domain.vercel.app
ALLOWED_ORIGINS=https://your-frontend-domain.vercel.app
```

Notes:

- Do not add `/login` or any route path inside `CLIENT_URL`
- `ALLOWED_ORIGINS` can contain multiple comma-separated values
- `PORT` is optional on Render because the platform injects it automatically

After deployment, verify:

```text
https://your-render-service.onrender.com/
https://your-render-service.onrender.com/api/health
```

### Frontend on Vercel

Use these settings for the frontend project:

- Root Directory: `frontend`
- Framework Preset: `Vite`
- Build Command: `npm run build`
- Output Directory: `dist`

Set this environment variable in Vercel:

```env
VITE_API_URL=https://your-render-service.onrender.com/api
```

Important:

- Include `/api` at the end of `VITE_API_URL`
- Redeploy the frontend after changing environment variables

## Common deployment mistakes

- `CLIENT_URL` set to `https://your-site.vercel.app/login` instead of the base domain
- `VITE_API_URL` missing `/api`
- Render root directory entered as `backend ` with an extra space
- Frontend still using an old deployment after env changes
- MongoDB Atlas network access not configured for the deployed backend

## Security note

Do not commit real secrets to this repository. Production credentials should only live in the deployment platform environment settings.

If database credentials or JWT secrets were exposed during testing, rotate them before using the app publicly.

## Current limitations

- No automated test suite yet
- No seed script for admin creation
- Basic validation only
- No rate limiting or helmet middleware yet

## Roadmap

- Add stronger request validation
- Add admin seed tooling
- Add automated tests
- Improve auth/session handling UX
- Add pagination and filtering for larger datasets
