# AgentHub — MERN Stack Task Distribution App

A full-stack MERN application for admin login, agent management, and distributing CSV task lists equally among agents.

---

## Features

- **Admin Login** — JWT-authenticated login with bcrypt password hashing
- **Agent Management** — Create, read, update, and delete agents with mobile + country code
- **CSV Upload & Distribution** — Upload CSV/XLS/XLSX files; tasks are distributed equally among all active agents (remainder distributed sequentially)
- **Distribution Viewer** — Per-agent tabbed view of distributed task items
- **Validation** — File type validation, form validation, duplicate checks, and error handling
- **Responsive UI** — Dark-themed, mobile-friendly interface

---

## Project Structure

```
mern-agent-app/
├── backend/
│   ├── controllers/
│   │   ├── authController.js      # Login + JWT issuance
│   │   ├── agentController.js     # Agent CRUD
│   │   └── listController.js      # CSV upload + distribution
│   ├── middleware/
│   │   ├── authMiddleware.js      # JWT verification
│   │   └── uploadMiddleware.js    # Multer file validation
│   ├── models/
│   │   ├── User.js                # Admin user schema
│   │   ├── Agent.js               # Agent schema
│   │   └── TaskList.js            # Distributed task list schema
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── agentRoutes.js
│   │   └── listRoutes.js
│   ├── .env                       # Environment variables
│   ├── server.js                  # Express entry point
│   └── package.json
│
├── frontend/
│   ├── public/index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Layout.js / Layout.css     # Sidebar + shell
│   │   │   ├── UI.js                      # Shared components (Button, Input, Modal…)
│   │   │   └── Components.css
│   │   ├── context/
│   │   │   └── AuthContext.js             # Global auth state
│   │   ├── pages/
│   │   │   ├── LoginPage.js / .css
│   │   │   ├── DashboardPage.js / .css
│   │   │   ├── AgentsPage.js / .css
│   │   │   └── ListsPage.js / .css
│   │   ├── utils/api.js                   # Axios instance + interceptors
│   │   ├── App.js                         # Router + protected routes
│   │   └── index.js
│   └── package.json
│
├── sample-data.csv    # 25-row test CSV
└── README.md
```

---

## Prerequisites

- **Node.js** v18+
- **MongoDB** running locally on port 27017 (or use a MongoDB Atlas URI)

---

## Setup & Run

### 1. Clone / extract the project

```bash
cd mern-agent-app
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Edit `.env` if needed (default values work for local MongoDB):

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/mern-agent-app
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
```

Start the backend:

```bash
# Development (with auto-restart)
npm run dev

# Production
npm start
```

The backend runs on **http://localhost:5000**

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

The frontend runs on **http://localhost:3000**

> The `"proxy": "http://localhost:5000"` setting in frontend/package.json routes all `/api` calls to the backend automatically.

### 4. Seed the Admin Account

The admin account is created automatically on first server start via the `/api/auth/seed` endpoint. Default credentials:

| Field    | Value               |
|----------|---------------------|
| Email    | admin@example.com   |
| Password | admin123            |

---

## Usage

### Login
1. Open http://localhost:3000
2. Enter `admin@example.com` / `admin123`
3. You're redirected to the Dashboard

### Add Agents
1. Navigate to **Agents** in the sidebar
2. Click **Add Agent**
3. Fill in Name, Email, Mobile (with country code), and Password
4. Click **Create Agent**
> You need at least 1 active agent before uploading a CSV.

### Upload & Distribute a CSV
1. Navigate to **Lists**
2. Drag & drop `sample-data.csv` (included in the project root) or click the upload zone
3. The file is parsed, validated, and tasks are distributed equally across all active agents
4. Click any uploaded list row to view the per-agent task distribution

---

## CSV Format

The uploaded file must contain these columns (case-insensitive):

| Column      | Type   | Required |
|-------------|--------|----------|
| FirstName   | Text   | Yes      |
| Phone       | Number | Yes      |
| Notes       | Text   | No       |

Use the included `sample-data.csv` (25 rows) to test distribution with 5 agents (5 tasks each).

---

## API Endpoints

### Auth
| Method | Endpoint          | Description          | Auth |
|--------|-------------------|----------------------|------|
| POST   | /api/auth/login   | Login + get JWT      | No   |
| POST   | /api/auth/seed    | Create default admin | No   |
| GET    | /api/auth/me      | Get current user     | Yes  |

### Agents
| Method | Endpoint          | Description          | Auth |
|--------|-------------------|----------------------|------|
| GET    | /api/agents       | List all agents      | Yes  |
| POST   | /api/agents       | Create agent         | Yes  |
| GET    | /api/agents/:id   | Get agent by ID      | Yes  |
| PUT    | /api/agents/:id   | Update agent         | Yes  |
| DELETE | /api/agents/:id   | Delete agent         | Yes  |

### Lists
| Method | Endpoint          | Description               | Auth |
|--------|-------------------|---------------------------|------|
| GET    | /api/lists        | Get all lists             | Yes  |
| POST   | /api/lists        | Upload + distribute CSV   | Yes  |
| GET    | /api/lists/:id    | Get list with distribution| Yes  |
| DELETE | /api/lists/:id    | Delete list               | Yes  |

---

## Distribution Algorithm

```
items per agent = Math.floor(totalItems / agentCount)
extra items     = totalItems % agentCount

Agent 0 → items [0 .. base + (0 < extra ? 1 : 0)]
Agent 1 → next slice…
…
```

**Example:** 25 items, 5 agents → 5 items each  
**Example:** 27 items, 5 agents → agents 0 & 1 get 6, agents 2–4 get 5

---

## Environment Variables

| Variable     | Default                                    | Description              |
|--------------|--------------------------------------------|--------------------------|
| PORT         | 5000                                       | Server port              |
| MONGODB_URI  | mongodb://localhost:27017/mern-agent-app   | MongoDB connection string |
| JWT_SECRET   | (change this!)                             | JWT signing secret        |
| JWT_EXPIRE   | 7d                                         | Token expiry              |

---

## Tech Stack

| Layer     | Technology                          |
|-----------|-------------------------------------|
| Frontend  | React 18, React Router v6, Axios    |
| Backend   | Node.js, Express.js                 |
| Database  | MongoDB, Mongoose                   |
| Auth      | JWT, bcryptjs                       |
| File      | Multer, xlsx (SheetJS)              |
| UI/UX     | Custom CSS, react-hot-toast         |
