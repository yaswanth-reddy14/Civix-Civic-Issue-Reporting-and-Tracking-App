# CiviX - Community Issue Reporting Platform

CiviX is a full-stack web app where citizens can report civic issues (for example potholes, waste, streetlight problems), volunteers can accept and resolve issues, and admins can monitor activity, manage users, and download reports.

## Features

- JWT-based authentication (register, login, profile, password update, account delete)
- Role-based access (`User`, `Volunteer`, `Admin`)
- Issue reporting with location and image upload
- Issue lifecycle tracking (`received`, `in-progress`, `resolved`)
- Volunteer accept/decline workflow
- Admin assignment and user role management
- Voting (upvote/downvote) and comments on issues
- Admin activity logs and downloadable admin PDF report

## Tech Stack

- Frontend: React + Vite + Tailwind + MUI
- Backend: Node.js + Express
- Database: MongoDB (Mongoose)
- Auth: JSON Web Token (JWT)
- File/Image handling: Multer + Cloudinary

## Project Structure

```text
Team-1/
|- Frontend/
|  |- src/
|  |- public/
|  |- package.json
|- Backend/
|  |- models/
|  |- routes/
|  |- middleware/
|  |- utils/
|  |- package.json
|- README.md
```

## Prerequisites

- Node.js `20.x`
- npm
- MongoDB connection string (local or Atlas)
- Cloudinary account (for issue image uploads)

## Environment Variables

Create `Backend/.env`:

```env
PORT=4000
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>/<db>?retryWrites=true&w=majority
JWT_SECRET=replace_with_strong_secret
FRONTEND_ORIGIN=http://localhost:5173,http://localhost:5174

# Required for image uploads
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Optional frontend env (`Frontend/.env`):

```env
VITE_API_URL=http://localhost:4000
```

Note: If `VITE_API_URL` is not set, frontend files already default to `http://localhost:4000`.

## Installation

### 1) Backend setup

```bash
cd Backend
npm install
```

### 2) Frontend setup

```bash
cd ../Frontend
npm install
```

## Run Locally

Open two terminals.

### Terminal A - start backend

```bash
cd Team-1/Backend
npm run dev
```

Backend runs on: `http://localhost:4000`

### Terminal B - start frontend

```bash
cd Team-1/Frontend
npm run dev
```

Frontend runs on: `http://localhost:5173` (or next available Vite port).

## NPM Scripts

Backend (`Backend/package.json`):

- `npm run dev` - Start backend with nodemon
- `npm start` - Start backend with node

Frontend (`Frontend/package.json`):

- `npm run dev` - Start Vite dev server
- `npm run build` - Production build
- `npm run preview` - Preview production build

## Main API Route Groups

- `/api/auth` - auth and profile operations
- `/api/issues` - issue CRUD, status, assignment, voting, comments
- `/api/admin/users` - admin user management
- `/api/admin-logs` - admin activity logs
- `/api/admin/reports/download-report` - download generated admin report (PDF)


