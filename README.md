# SkillBridge — Attendance Management System

A role-based attendance management platform built for educational institutions and training programmes with secure authentication, attendance tracking, batch management, and institution-level reporting.

---

## Live URLs

| Service  | URL                               |
| -------- | --------------------------------- |
| Frontend | https://atfrontend.devchauhan.com |
| Backend  | https://atbackend.devchauhan.com  |
| API Base | https://atbackend.devchauhan.com  |

---

## Test Accounts

| Role               | Email                          | Password       |
| ------------------ | ------------------------------ | -------------- |
| Student            | student.test@yopmail.com       | DevChauhan@123 |
| Trainer            | trainer.test@yopmail.com       | DevChauhan@123 |
| Institution Admin  | institution.test@yopmail.com   | DevChauhan@123 |
| Programme Manager  | manager.test@yopmail.com       | DevChauhan@123 |
| Monitoring Officer | monitor.test@yopmail.com       | DevChauhan@123 |

> Note: These accounts use Yopmail disposable inboxes. Verification emails can be viewed by visiting https://yopmail.com and entering the email address.

---

## Features

### Student

* Sign up and login
* View enrolled sessions
* Mark attendance (Present / Late)
* Join batches using invite links
* Cannot mark attendance twice for the same session

### Trainer

* Create batches
* Create sessions
* Generate invite links
* View attendance records
* Restricted to own batches only

### Institution Admin

* View institution batches
* Create batches
* Delete batches
* View attendance summaries
* Cannot access batches of other institutions

### Programme Manager

* Create institutions
* Delete institutions
* Assign trainers and institution admins
* View programme-wide statistics
* View institution summaries

### Monitoring Officer

* Read-only access
* View attendance reports
* View institution summaries
* No create/update/delete permissions

---

## Typical Workflow

1. Programme Manager creates an Institution

2. Programme Manager assigns:

   * Trainer
   * Institution Admin

3. Trainer creates a Batch

4. Trainer generates an Invite Link

5. Student joins Batch using Invite Link

6. Trainer creates Sessions

7. Student marks attendance

8. Trainer views attendance

9. Institution Admin views batch summaries

10. Programme Manager and Monitoring Officer view programme-wide reports

---

## Tech Stack

| Layer           | Technology        |
| --------------- | ----------------- |
| Frontend        | React + Vite      |
| Backend         | Node.js + Express |
| Database        | PostgreSQL        |
| ORM             | Prisma            |
| Authentication  | Clerk             |
| Process Manager | PM2               |
| Web Server      | Nginx             |
| Hosting         | aaPanel           |

---

## Project Structure

```text
AttendanceManagement

├── backend
│   ├── prisma
│   ├── src
│   │   ├── routes
│   │   ├── middleware
│   │   ├── controllers
│   │   └── utils
│   └── package.json

├── frontend
│   ├── src
│   ├── public
│   └── package.json
```

---

## Local Setup

### Clone Repository

```bash
git clone https://github.com/ChauhanDev07/AttendanceManagement

cd AttendanceManagement
```

---

### Backend Setup

```bash
cd backend

npm install
```

Create:

```bash
.env
```

Example:

```env
DATABASE_URL=postgresql://project1:project%401@127.0.0.1:5432/project1

CLERK_SECRET_KEY=YOUR_CLERK_SECRET

FRONTEND_URL=https://atfrontend.devchauhan.com

PORT=4000

NODE_ENV=production
```

Generate Prisma Client:

```bash
npx prisma generate
```

Push Schema:

```bash
npx prisma db push
```

Start Backend:

```bash
npm run dev
```

or

```bash
node src/index.js
```

---

### Frontend Setup

```bash
cd frontend

npm install
```

Create:

```bash
.env
```

Example:

```env
VITE_API_URL=https://atbackend.devchauhan.com

VITE_CLERK_PUBLISHABLE_KEY=YOUR_CLERK_PUBLISHABLE_KEY
```

Run:

```bash
npm run dev
```

Default:

```text
http://localhost:5173
```

Build:

```bash
npm run build
```

---

## Deployment

### Frontend

Hosted using:

* aaPanel Website
* Nginx
* Static React build

Build:

```bash
npm install

npm run build
```

Website Root:

```text
/www/wwwroot/AttendanceManagement/frontend/dist
```

---

### Backend

Hosted using:

* aaPanel Node Project
* PM2

Start:

```bash
node src/index.js
```

or

```bash
pm2 start src/index.js --name skillbridge

pm2 save
```

---

### PostgreSQL

Self Hosted PostgreSQL

Connection:

```env
DATABASE_URL="postgresql://project1:project%401@127.0.0.1:5432/project1"
```

Database:

```text
Database : project1

Username : project1

Port : 5432
```

---

### SSL

SSL certificates managed using:

* Let's Encrypt
* aaPanel SSL Manager

Domains:

```text
https://atfrontend.devchauhan.com

https://atbackend.devchauhan.com
```

---

## API Endpoints

| Method | Endpoint                      | Access                                  |
| ------ | ----------------------------- | --------------------------------------- |
| POST   | /users/sync                   | Any                                     |
| GET    | /users/me                     | Authenticated                           |
| POST   | /batches                      | TRAINER, INSTITUTION, PROGRAMME_MANAGER |
| GET    | /batches/my                   | TRAINER                                 |
| POST   | /batches/join-by-code         | STUDENT                                 |
| POST   | /batches/:id/invite           | TRAINER                                 |
| POST   | /batches/:id/join             | STUDENT                                 |
| GET    | /batches/:id/summary          | INSTITUTION                             |
| DELETE | /batches/:id                  | INSTITUTION, PROGRAMME_MANAGER          |
| POST   | /sessions                     | TRAINER                                 |
| GET    | /sessions/my                  | STUDENT                                 |
| GET    | /sessions/trainer             | TRAINER                                 |
| GET    | /sessions/:id/attendance      | TRAINER                                 |
| POST   | /attendance/mark              | STUDENT                                 |
| GET    | /institutions                 | PROGRAMME_MANAGER, MONITORING_OFFICER   |
| POST   | /institutions                 | PROGRAMME_MANAGER                       |
| DELETE | /institutions/:id             | PROGRAMME_MANAGER                       |
| POST   | /institutions/:id/assign-user | PROGRAMME_MANAGER                       |
| GET    | /institutions/users/all       | PROGRAMME_MANAGER                       |
| GET    | /institutions/:id/summary     | PROGRAMME_MANAGER                       |
| GET    | /institutions/:id/batches     | INSTITUTION, PROGRAMME_MANAGER          |
| GET    | /programme/summary            | PROGRAMME_MANAGER, MONITORING_OFFICER   |

All endpoints return **403 Forbidden** if the caller role is not permitted.

---

## Schema Decisions

* Attendance has unique `(sessionId, studentId)` constraint preventing double attendance.
* Invite links use UUID invite codes.
* Explicit join tables for batch memberships.
* Clerk JWT stores role in `publicMetadata`.
* Internal IDs remain separate from Clerk IDs.
* Ownership checks enforced server-side.

---

## Fully Working

✅ Role-based authentication

✅ Student attendance

✅ Batch invite system

✅ Trainer session management

✅ Institution dashboard

✅ Programme-wide statistics

✅ Monitoring officer read-only dashboard

✅ Server-side ownership checks

---

## Future Improvements

* Email notifications
* Pagination
* Bulk operations
* Session time-window attendance
* Automatic absent marking

---

## Author

**Dev Chauhan**

Built with React, Node.js, Prisma, PostgreSQL, Clerk and deployed on aaPanel.