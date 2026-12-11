Dengue Dashboard & Monitoring System

A full-stack web application for tracking daily dengue hospital admissions and deaths in the eight divisions of Bangladesh. Anyone can view the public dashboard. Registered users keep a personal watchlist and share divisions in teams with per-member permissions. Admins manage data, users and content, and review an activity log and security view.

CSE309 Final Project, Independent University, Bangladesh. Student ID 2221978, Section 5.

## 🔗 Live Application & API Docs
- **Dashboard:** [Live Application](https://2221978sec-05.vercel.app)
- **API Documentation:** [Swagger UI Docs](https://2221978sec-05.vercel.app/api/docs)

The frontend and the API share one domain; the API lives under /api/v1.

## Environment variables
DATABASE_URL, JWT_SECRET, PASSWORD_PEPPER, ADMIN_SIGNUP_CODE

Tech stack
Frontend: React 19, TypeScript, Vite, React Router (hash routes), Recharts
Backend: FastAPI (Python 3.10+), SQLModel, PyJWT, Argon2id (argon2-cffi)
Database: Supabase PostgreSQL (SQLite is used locally when DATABASE_URL is empty, and in tests)
Deployment: Vercel (static frontend and serverless API in one project)

Features
Public dashboard: admissions, deaths, fatality rate, daily average and peak day, with charts (trend by day/week/month/year, year-over-year, divisions ranked, share by division, weekday average) and a day report.
Authentication: sign up and log in, 15-minute JWT access token, rotating httpOnly refresh cookie, real logout, session list with revoke, profile and password change, account lockout after 5 wrong passwords.
Role based access control: roles user and admin, one permission module on the server, ownership of watchlist items, admin safety rules (no self role change, no banning admins).
Watchlist: follow a division with an alert level; the item shows an alert when the latest admissions reach it.
Teams: shared divisions with an assignee; the owner gives each member any mix of create, update and assign. Only the owner can delete, rename or manage members.
Admin dashboard: overview, users (search, filters, ban, unban, role change, bulk actions), content moderation, activity log, security view, CSV exports.
Audit log: login, failed login, logout, password change, role change, ban, delete and export events with user, IP address, browser and time.

Run locally:

Requirements: Python 3.10 or newer, Node.js 20 or newer.

powershell
git clone https://github.com/Oishe1978/2221978_sec-5_DengueDashboard.git
cd 2221978_sec-5_DengueDashboard\backend
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install pytest
copy .env.example .env      # then fill in the values below
python -m scripts.create_tables
python -m scripts.import_seed     # loads the 8,336 daily rows
$env:DEMO_PASSWORD = "choose-a-demo-password"
python -m scripts.seed_demo       # demo accounts, watchlist items, one team
fastapi dev main.py               # API on http://localhost:8000 (docs at /api/docs)

In a second terminal:

powershell
cd frontend
npm install
npm run dev                       # http://localhost:5173 (/api is proxied to port 8000)

Run the tests (from backend): pytest tests -q

Demo accounts

Created by backend/scripts/seed_demo.py. Passwords are in the submission form and the PDF report, not in this file.

User ID:                             Role:
admin.demo@dengue.gov.bd             Admin
admin0@gov.bd                        Admin
user3@gmail.com                      User
user2@gmail.com                      User

Group with Mixed Permissions:
user4@gmail.com: view only
user3@gmail.com: assign only
admin1@gmail.com"

Project structure
backend/   FastAPI app: app/auth, app/rbac, app/admin, app/audit, app/reports,
           app/stats, app/watchlist, app/teams; data/, migrations/, scripts/, tests/
frontend/  React app: src/pages, src/pages/admin, src/auth, src/api, src/components
docs/      PRD, SRS, TDD and report notes
vercel.json  routes /api/* to the backend and everything else to the frontend

Deployment notes
Pushing to main redeploys on Vercel. Changing an environment variable needs a redeploy to take effect.
Tables are created at startup. Changes to existing tables are applied with the SQL files in backend/migrations.
Free Supabase projects pause after about a week of inactivity. If the site shows "Request failed (500)", open the Supabase dashboard and click Restore project; no redeploy is needed.

Limitations

See section E3 of the final report. Main points: no separate CSRF token, no email verification or password reset, and only Dhaka uses real figures from the health authority (the other divisions are generated demo data).
