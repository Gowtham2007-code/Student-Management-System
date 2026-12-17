<div align="center">

# 🎓 Student Management System

### A secure, full-stack admin panel for managing student records — built with the MERN stack

<p>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
</p>

<p>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/JWT-Authentication-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js" />
  <img src="https://img.shields.io/badge/Mongoose-880000?style=flat-square&logo=mongoose&logoColor=white" alt="Mongoose" />
  <img src="https://img.shields.io/badge/License-MIT-6366f1?style=flat-square" alt="License" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
</p>

<p>
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-api-reference">API Reference</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

</div>

---

## 📖 Overview

**Student Management System** is a full-stack web application that lets an administrator securely manage student records from a clean, modern dashboard. It combines a **React + Vite** frontend with a **Node.js + Express** REST API and a **MongoDB** database, protected by **JWT authentication**.

Administrators can log in, add, view, edit and delete students, search and filter the records instantly, and track enrollment trends through interactive charts.

> 💡 **Why this project?** It demonstrates a complete real-world workflow: authentication, protected REST APIs, database modelling, form validation, state management, data visualisation and a responsive UI — all in one codebase.

---

## ✨ Features

### 🔐 Authentication & Security
- Secure **admin login** with JWT (token expires after 24 hours)
- Passwords stored as **bcrypt hashes** — never in plain text
- All `/students` API routes are **protected by middleware**
- Automatic logout when the session expires
- Generic login error messages (no username enumeration)

### 👨‍🎓 Student Management (CRUD)
- ➕ **Add** students with full validation
- 👁️ **View** a detailed student profile page
- ✏️ **Edit** existing records
- 🗑️ **Delete** with a confirmation prompt
- 🚫 Duplicate **email** and **roll number** detection with friendly messages

### 📊 Dashboard & Analytics
- Live statistics: total students, total branches, and per-year counts
- Interactive **bar charts** — students per year and students per branch
- Empty states and loading spinners for a polished experience

### 🔎 Smart Data Handling
- **Search** across name, roll number, email and branch
- **Filter** by branch and academic year
- **Sort** by name (A→Z / Z→A) or date added (newest / oldest)
- **Pagination** (6 students per page) that resets intelligently when filters change

### ✅ Validation
- Name: letters only
- Roll number: must match the format `24A81A4341`
- Year: between 1 and 4
- Email: valid format, stored in lowercase
- Inline error messages under every field

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| **Frontend** | React 19, Vite | UI components & fast dev tooling |
| **Charts** | Chart.js, react-chartjs-2 | Dashboard visualisations |
| **Backend** | Node.js, Express 5 | REST API server |
| **Database** | MongoDB, Mongoose 9 | Data storage & schema modelling |
| **Auth** | jsonwebtoken, bcryptjs | Token auth & password hashing |
| **Config** | dotenv | Environment variables |
| **Utilities** | cors | Cross-origin requests |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[👤 Admin<br/>Browser] -->|React + Vite| B[⚛️ Frontend<br/>localhost:5173]
    B -->|HTTP + Bearer JWT| C[🟢 Express API<br/>localhost:5000]
    C -->|Auth Middleware| D{Valid token?}
    D -->|Yes| E[(🍃 MongoDB)]
    D -->|No| F[❌ 401 Unauthorized]
    E --> C
    C --> B
```

### Authentication flow

```mermaid
sequenceDiagram
    participant A as Admin
    participant F as React App
    participant S as Express API
    participant D as MongoDB

    A->>F: Enter username & password
    F->>S: POST /admin/login
    S->>D: Find admin by username
    D-->>S: Admin document (hashed password)
    S->>S: bcrypt.compare()
    S-->>F: JWT token + admin info
    F->>F: Save token in localStorage
    F->>S: GET /students (Authorization: Bearer token)
    S->>S: Verify JWT
    S-->>F: Student data
    F-->>A: Dashboard
```

---

## 📁 Project Structure

```
Student-Management-System/
│
├── 📂 backend/
│   ├── 📂 middleware/
│   │   └── authMiddleware.js     # JWT verification
│   ├── 📂 models/
│   │   ├── Admin.js              # Admin schema
│   │   └── Student.js            # Student schema
│   ├── createAdmin.js            # One-time admin seeding script
│   ├── server.js                 # Express app, routes & DB connection
│   └── package.json
│
├── 📂 frontend/
│   ├── 📂 public/
│   ├── 📂 src/
│   │   ├── App.jsx               # Main app: dashboard, CRUD, filters, charts
│   │   ├── Login.jsx             # Admin login page
│   │   ├── Sidebar.jsx           # Navigation sidebar
│   │   ├── App.css · Login.css · Sidebar.css · index.css
│   │   └── main.jsx              # React entry point
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## 🗄️ Data Models

### Student

| Field | Type | Rules |
|:------|:-----|:------|
| `name` | String | Required, trimmed |
| `rollNo` | String | Required, **unique**, trimmed |
| `branch` | String | Required, trimmed |
| `year` | Number | Required |
| `email` | String | Required, **unique**, trimmed, lowercased |
| `createdAt` / `updatedAt` | Date | Added automatically |

### Admin

| Field | Type | Rules |
|:------|:-----|:------|
| `username` | String | Required, **unique**, trimmed |
| `password` | String | Required, stored as a bcrypt hash |
| `createdAt` / `updatedAt` | Date | Added automatically |

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) **v18 or higher**
- [npm](https://www.npmjs.com/)
- A [MongoDB](https://www.mongodb.com/) database — local, or a free cloud cluster on [MongoDB Atlas](https://www.mongodb.com/atlas)

### 1️⃣ Clone the repository

```bash
git clone https://github.com/Gowtham2007-code/Student-Management-System.git
cd Student-Management-System
```

### 2️⃣ Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` folder:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/student-management
JWT_SECRET=replace_this_with_a_long_random_secret_string
```

> 🔑 Generate a strong secret with:
> ```bash
> node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
> ```

Create the admin account (run **once**):

```bash
node createAdmin.js
```

Start the server:

```bash
node server.js
```

You should see:

```
MongoDB connected successfully
Server running at http://localhost:5000
```

### 3️⃣ Set up the frontend

Open a **new terminal**:

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser. 🎉

> ⚠️ The frontend currently calls the API at `http://localhost:5000`, so keep `PORT=5000` in your `.env`.

### 🔑 Default admin login

| Username | Password |
|:---------|:---------|
| `admin` | `admin123` |

> 🚨 **Security warning:** these credentials come from the seeding script and are public in this repository. **Change the password (or edit `createAdmin.js` before running it) for any real deployment.**

---

## 📡 API Reference

**Base URL:** `http://localhost:5000`

### Authentication

#### `POST /admin/login`

Logs in the admin and returns a JWT.

**Request body**
```json
{
  "username": "admin",
  "password": "your_password"
}
```

**Success response — `200 OK`**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6...",
  "admin": { "id": "665f...", "username": "admin" }
}
```

| Status | Meaning |
|:------:|:--------|
| `400` | Username or password missing |
| `401` | Invalid username or password |
| `500` | Server error |

### Students 🔒

> All student endpoints require the header:
> `Authorization: Bearer <your_jwt_token>`

| Method | Endpoint | Description | Success |
|:------:|:---------|:------------|:-------:|
| `POST` | `/students` | Create a new student | `201` |
| `GET` | `/students` | Get all students | `200` |
| `GET` | `/students/:id` | Get one student | `200` |
| `PUT` | `/students/:id` | Update a student | `200` |
| `DELETE` | `/students/:id` | Delete a student | `200` |

**Example — create a student**

```bash
curl -X POST http://localhost:5000/students \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Rahul Sharma",
    "rollNo": "24A81A4341",
    "branch": "CAI",
    "year": 2,
    "email": "rahul@example.com"
  }'
```

**Example response — `201 Created`**
```json
{
  "_id": "665f1c2e9b1e8a001f3a7c10",
  "name": "Rahul Sharma",
  "rollNo": "24A81A4341",
  "branch": "CAI",
  "year": 2,
  "email": "rahul@example.com",
  "createdAt": "2026-01-10T08:30:00.000Z",
  "updatedAt": "2026-01-10T08:30:00.000Z"
}
```

**Common error responses**

| Status | Example message |
|:------:|:----------------|
| `400` | `Email already exists. Please use a different email.` |
| `400` | `Roll number already exists. Please use a different roll number.` |
| `400` | `Name is required, Year is required` |
| `401` | `Access denied. Please login first.` |
| `401` | `Invalid or expired token. Please login again.` |
| `404` | `Student not found` |

---

## 🖼️ Screenshots

> 📌 Add your own screenshots to a `docs/screenshots/` folder and they will appear here.

| Login | Dashboard |
|:-----:|:---------:|
| ![Login](docs/screenshots/login.png) | ![Dashboard](docs/screenshots/dashboard.png) |

| Student Management | Student Profile |
|:------------------:|:---------------:|
| ![Students](docs/screenshots/students.png) | ![Profile](docs/screenshots/profile.png) |

---

## 🔒 Security Notes

**Already implemented**
- ✅ bcrypt password hashing (10 salt rounds)
- ✅ JWT-protected API routes with 24-hour expiry
- ✅ Generic login errors to prevent username enumeration
- ✅ `.env` excluded from version control

**Recommended before production**
- 🔸 Change the default admin credentials
- 🔸 Add login rate limiting (`express-rate-limit`)
- 🔸 Add `helmet` and restrict CORS to your frontend origin
- 🔸 Mirror the frontend validation (roll number format, year range) in the Mongoose schema
- 🔸 Consider httpOnly cookies instead of `localStorage` for the token

---

## 🗺️ Roadmap

- [ ] Server-side pagination, search and sorting
- [ ] Export student data to CSV / Excel
- [ ] Backend validation matching the frontend rules
- [ ] Environment-based API URL (`VITE_API_URL`)
- [ ] Split `App.jsx` into reusable components and hooks
- [ ] Student attendance and marks tracking
- [ ] Profile photo upload
- [ ] Admin password change & multiple roles
- [ ] Unit and integration tests (Jest + Supertest)
- [ ] Docker setup and CI/CD pipeline
- [ ] Live deployment (Vercel + Render + MongoDB Atlas)

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

1. **Fork** the repository
2. **Create** your feature branch — `git checkout -b feature/amazing-feature`
3. **Commit** your changes — `git commit -m "Add amazing feature"`
4. **Push** to the branch — `git push origin feature/amazing-feature`
5. **Open** a Pull Request

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Gowtham**

[![GitHub](https://img.shields.io/badge/GitHub-Gowtham2007--code-181717?style=for-the-badge&logo=github)](https://github.com/Gowtham2007-code)

---

<div align="center">

### ⭐ If you found this project useful, please give it a star! ⭐

Made with ❤️ using the MERN Stack

</div>
