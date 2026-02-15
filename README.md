# Student Skill Intelligence Platform (MVP)

A platform for students to manage profiles, academic records, and certificates, serving as a foundation for AI-driven skill analysis.

## Tech Stack
- **Frontend**: React (Vite), TailwindCSS
- **Backend**: Node.js, Express.js
- **Database**: SQLite (via Prisma ORM)
- **Authentication**: JWT

## Prerequisites
- Node.js (v16+)
- npm

## Setup & Running

### 1. Database & Backend
```bash
cd server
npm install
npx prisma migrate dev --name init # Initialize SQLite DB
npm start # Runs on http://localhost:5000
```

### 2. Frontend
Open a new terminal:
```bash
cd client
npm install
npm run dev # Runs on http://localhost:5173
```

## Features
1. **Register/Login**: Create an account.
2. **Dashboard**: View user details.
3. **Profile**: 
   - Update Bio and Skills.
   - Upload Academic Records.
   - Upload Certificates.
   - View uploaded files.

## Note
- Uploaded files are stored in `server/uploads`.
- SQLite database is stored in `server/dev.db`.
