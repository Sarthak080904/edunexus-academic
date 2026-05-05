# EduNexus Academic

EduNexus Academic is a full-stack school communication platform for admins, teachers, and parents. It centralizes attendance, homework, timetable management, parent-teacher messaging, student admission, and role-based dashboards in one web application.

## Features

- JWT-based login for admin, teacher, and parent users
- Role-protected Express API routes
- Admin dashboard for classes, divisions, subjects, teacher assignments, students, and parent accounts
- Teacher attendance marking, homework creation, timetable views, and messaging
- Parent views for attendance history, homework, timetable, and teacher conversations
- Supabase PostgreSQL schema with normalized academic tables
- Seeded demo accounts for quick evaluation
- Responsive HTML, CSS, JavaScript, and Bootstrap frontend

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Backend | Node.js, Express.js |
| Database | Supabase PostgreSQL |
| Authentication | JWT, bcryptjs |
| Tooling | dotenv, morgan, nodemon |

## Project Structure

```text
Parent-Student/
├── database/
│   ├── 001_auth_schema.sql
│   ├── 002_school_master_schema.sql
│   ├── 003_attendance_schema.sql
│   ├── 004_timetable_homework_schema.sql
│   ├── 005_messaging_schema.sql
│   ├── 006_parent_admission_fields.sql
│   ├── 007_remove_parent_name.sql
│   └── 008_class_wise_subjects.sql
├── public/
│   ├── css/
│   ├── js/
│   ├── pages/
│   └── index.html
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   └── server.js
├── report/
│   └── EduNexus_70_Page_Report_Given_Format.md
├── .env.example
├── package.json
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local `.env` file from the example:

```bash
copy .env.example .env
```

Fill in your Supabase values:

```env
PORT=5000
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
JWT_SECRET=replace-this-with-a-long-random-secret
```

Keep the Supabase service role key on the backend only. Do not expose it in frontend JavaScript or commit it to GitHub.

### 4. Create the database schema

Open the Supabase SQL Editor and run the SQL files in this order:

```text
database/001_auth_schema.sql
database/002_school_master_schema.sql
database/003_attendance_schema.sql
database/004_timetable_homework_schema.sql
database/005_messaging_schema.sql
database/006_parent_admission_fields.sql
database/007_remove_parent_name.sql
database/008_class_wise_subjects.sql
```

### 5. Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:5000
```

## Demo Accounts

After running the SQL seed files, use these demo users:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@edunexus.test` | `Password@123` |
| Teacher | `teacher@edunexus.test` | `Password@123` |
| Parent | `parent@edunexus.test` | `Password@123` |

## Main Modules

| Module | Description |
| --- | --- |
| Authentication | Login, JWT generation, role-based route access |
| Admin | Academic years, classes, divisions, subjects, parents, teachers, students |
| Attendance | Teacher attendance marking and parent attendance history |
| Timetable | Admin timetable creation and parent timetable view |
| Homework | Teacher homework assignment and parent homework tracking |
| Messaging | Parent-teacher conversations linked to students and subjects |

## API Overview

| Route Prefix | Purpose |
| --- | --- |
| `/api/auth` | Login and current-user session checks |
| `/api/admin` | Admin master-data operations |
| `/api/attendance` | Attendance workflows |
| `/api/timetable` | Timetable workflows |
| `/api/homework` | Homework workflows |
| `/api/messaging` | Parent-teacher messaging |
| `/api/dashboard` | Role-specific dashboard summaries |
| `/api/health` | Server health check |

## Security Notes

- `.env` is ignored by Git and should never be committed.
- `SUPABASE_SERVICE_ROLE_KEY` must only be used in backend code.
- Demo credentials are for development and presentation only.
- For production, use stronger password policies, refresh tokens, rate limiting, and HTTPS-only cookies.

## Future Improvements

- Add parent verification approval workflows
- Add edit/archive actions for homework, timetable, and messaging
- Add automated tests for controllers and protected routes
- Add notification support for new homework and messages
- Add deployment documentation and a hosted demo

## Project Report

The detailed academic report is included at:

```text
report/EduNexus_70_Page_Report_Given_Format.md
```
