# SkillNest — Mini Product Platform Challenge

Submission for Smarrtifai "Web Developer & UI/UX" assignment.

## What's included

- `/wireframes/wireframes.html` — low-fidelity wireframes for Landing, Login/Register,
  Course Listing, Course Detail, Admin Dashboard (open in any browser).
- `/backend` — Node.js + Express + MongoDB API (JWT auth, course CRUD, enrollment).
- `/frontend` — React app (all 5 screens, connects to the backend API).
- `wordpress-content.md` — ready-to-paste content for the WordPress marketing site + Hostinger setup steps.

## How the MERN app works

- First user who registers automatically becomes **admin** (simple bootstrap rule —
  see `backend/routes/auth.js`). Register that account first, then all later
  registrations are normal students.
- Admin logs in → **Admin Dashboard** → add/edit/delete courses.
- Any visitor can browse **Course Listing** and **Course Detail** pages without logging in.
- A logged-in student clicks **Enroll Now** on a course detail page.
- **My Dashboard** shows a student's enrolled courses.

## Running it locally (needs Node.js installed on your laptop)

### 1. Backend
```
cd backend
npm install
cp .env.example .env
```
Edit `.env`:
- `MONGO_URI` — get a free connection string from MongoDB Atlas (atlas.mongodb.com,
  free M0 cluster, then Database → Connect → Drivers → copy the URI, replace
  `<username>`/`<password>` with your Atlas DB user).
- `JWT_SECRET` — any long random string.

Then:
```
npm start
```
API runs on `http://localhost:5000`.

### 2. Frontend
```
cd frontend
npm install
cp .env.example .env
npm start
```
App runs on `http://localhost:3000`.

## Deployment (free tiers)

**Backend → Render.com**
1. Push this project to a GitHub repo.
2. Render.com → New → Web Service → connect your repo → root directory `backend`.
3. Build command: `npm install`  |  Start command: `npm start`.
4. Add environment variables (`MONGO_URI`, `JWT_SECRET`, `CLIENT_URL`) in Render's dashboard.
5. Deploy — copy the live backend URL (e.g. `https://skillnest-api.onrender.com`).

**Frontend → Vercel**
1. Vercel.com → New Project → import the same GitHub repo → root directory `frontend`.
2. Add environment variable `REACT_APP_API_URL` = `https://skillnest-api.onrender.com/api`.
3. Deploy — copy the live frontend URL for submission.

**Database → MongoDB Atlas**
Free M0 cluster (atlas.mongodb.com) — whitelist `0.0.0.0/0` under Network Access
for Render to connect.

**WordPress → Hostinger**
See `wordpress-content.md` for step-by-step instructions and page content.

## Submission checklist (from the assignment)

- [ ] Wireframes (this repo's `wireframes.html`, or redraw in Figma if preferred)
- [ ] WordPress site live on Hostinger (Home, About, Courses, Contact)
- [ ] MERN frontend + backend deployed, live URLs ready
- [ ] GitHub repo link (push this whole folder)
- [ ] Admin/test credentials noted for the reviewer
- [ ] 1–3 min video walkthrough recorded
- [ ] Submit as PDF (max 10 pages) with all links
