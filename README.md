# COMP229 Assignment 3 — Ting-Yang Chou Portfolio

Built by extending the submitted Assignment 2 (which was based on Assignment 1). Original React pages, design and images are retained.

## Requirements
Node.js (compatible with the existing Vite version), npm, MongoDB locally or Atlas.

## Run
1. Copy `.env.example` to `.env` in the project root. Configure MONGO_URI, JWT_SECRET, ADMIN_EMAIL and ADMIN_PASSWORD. Never commit `.env`.
2. From project root: `npm install` and `npm install --prefix client`.
3. Run `npm run seed:admin` to create/update the MongoDB admin account (credentials are configured locally, never published).
4. Run `npm run dev` and open the Vite URL printed in the terminal (typically http://localhost:5173).
5. Navigate to Sign In / Sign Up and API Dashboard. Sign up a regular user and verify read-only access; sign in as seeded admin to create, edit and delete projects, qualifications and contacts.
6. Contact Me form saves a contact record. The admin can review these in the dashboard.

## API
POST /api/auth/signup; POST /api/auth/signin; GET /api/auth/signout; GET /api/auth/me (JWT). GET /api/projects and /api/qualifications public. POST/PUT/DELETE require an authenticated admin. Contacts list and changes require admin; public contact form POST is handled by the separate public submission endpoint described below.

## Notes
The admin is seeded in MongoDB, not registered through public signup. The backend enforces roles, not just the frontend. Sign out removes the JWT from sessionStorage; existing tokens expire after two hours (no server-side revocation). For production use HTTPS and stronger server-side session revocation.

## Submission checklist
- Run and test with MongoDB; verify all pages and both roles.
- Take screenshots of Home, Projects, Education, Contact, Sign Up, Sign In, Admin CRUD and MongoDB records.
- Add screenshots to the accompanying Word report.
- Push the project to your GitHub repository without `.env` or `node_modules` and submit the repository URL.
