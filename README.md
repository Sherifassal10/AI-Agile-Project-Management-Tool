# 🚀 AI Sprint — AI-Powered Agile Project Management Tool

**AI Sprint** is a full-stack agile project management platform that uses AI to turn a simple project idea into a ready-to-work task board. Instead of manually writing out backlogs, just describe your project goal and let AI break it down into structured, actionable tasks — complete with priorities and development phases — organized on a Kanban board your whole team can collaborate on.

---

## ✨ What Makes It Different

Traditional project management tools make *you* do the planning. AI Sprint flips that: describe what you want to build, and an AI model (Qwen2.5-7B-Instruct) instantly analyzes your goal and generates a complete task breakdown — saving hours of manual backlog grooming and giving teams a running start from day one.

---

## 🧩 Core Features

### 🤖 AI-Generated Task Breakdown
- Enter a **project name** and **description**, and AI Sprint automatically generates a full set of tasks.
- Each generated task includes a **title**, **description**, **priority** (`low` / `medium` / `high`), and **phase** (`planning`, `design`, `development`, `testing`, `deployment`).
- A guided loading experience shows the AI's progress — analyzing scope, identifying milestones, and creating the task breakdown.
- Built-in validation ensures the AI always returns a clean, structured, and predictable response.

### 📋 Kanban Task Board
- Visual board with **Backlog → In Progress → Review → Completed** columns.
- Create, edit, and delete tasks manually alongside AI-generated ones.
- Real-time search and status filtering to quickly find what you need.
- Live project progress tracking based on completed vs. total tasks.

### 📁 Project Management
- Create, update, and delete projects with ease.
- Dashboard overview with stats: total projects, active projects, and completed projects.
- Searchable project list with clean, card-based visuals.

### 👥 Team Collaboration
- Invite teammates directly by email — if they don't have an account yet, one is created automatically with a secure temporary password.
- Branded email invitations delivered via Nodemailer.
- Assign tasks to specific team members (restricted to the project owner for accountability).
- View all members of your team at a glance.

### 🔐 Secure Authentication
- Traditional **email/password** signup & login with hashed passwords (bcrypt) and JWT-based sessions.
- **Social login** support via **Google OAuth 2.0** and **GitHub OAuth**.
- Protected API routes secured with token verification middleware.

### 🎨 Modern, Responsive UI
- Built with **React 19**, **TypeScript**, and **Tailwind CSS 4** for a clean, fast, responsive experience.
- Toast notifications for instant feedback on every action.
- Form validation powered by **React Hook Form + Zod**.

---

## 🛠️ Tech Stack

### Frontend (`ai-sprint-main`)
| Technology | Purpose |
|---|---|
| ⚛️ React 19 + TypeScript | Core UI framework |
| ⚡ Vite | Build tool & dev server |
| 🗂️ Redux Toolkit | Global state management (auth, projects, tasks, modals, invitations) |
| 🎨 Tailwind CSS 4 | Styling |
| 🧭 React Router 7 | Client-side routing |
| 📝 React Hook Form + Zod | Form handling & validation |
| 🌐 Axios | API communication |
| 🔔 React Toastify | Notifications |

### Backend (`AI-Sprint-Backend-dev`)
| Technology | Purpose |
|---|---|
| 🟢 Node.js + Express 5 | REST API server |
| 🍃 MongoDB + Mongoose | Database & ODM |
| 🔑 JWT + bcryptjs | Authentication & password security |
| 🔐 Passport.js | Google & GitHub OAuth strategies |
| ✉️ Nodemailer | Team invitation emails |
| 🤗 Hugging Face Inference API (Qwen2.5-7B-Instruct) | AI task generation engine |

---

## 🗂️ Project Structure

```
├── ai-sprint-main/              # Frontend (React + TypeScript + Vite)
│   └── src/
│       ├── components/          # UI components (projects, tasks, board, layout, forms)
│       ├── features/            # Redux Toolkit slices & async actions
│       ├── pages/                # Route-level pages (Dashboard, Tasks, Auth)
│       ├── services/             # API service layer
│       ├── hooks/                 # Custom React hooks
│       └── types/                  # Shared TypeScript types
│
└── AI-Sprint-Backend-dev/        # Backend (Node.js + Express + MongoDB)
    └── src/
        ├── modules/
        │   ├── auth/              # Signup, signin, Google & GitHub OAuth
        │   └── controllers/       # Project, task, and team controllers
        ├── models/                 # Mongoose schemas (User, Project, Task, Team)
        ├── services/                # AI task generation & email service
        ├── middleware/               # Request validation & auth middleware
        ├── routes/                   # API route definitions
        └── utils/                     # Token, password & prompt utilities
```

---

## 🔗 API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/auth/signup` | Register a new user |
| `POST` | `/auth/signin` | Log in with email & password |
| `GET` | `/auth/google` | Sign in with Google |
| `GET` | `/auth/github` | Sign in with GitHub |
| `POST` | `/api/v1/projects` | Create a project + AI-generate its tasks |
| `GET` | `/api/v1/projects` | List all accessible projects |
| `GET` | `/api/v1/projectdetails/:projectId` | Get a project with its tasks |
| `PATCH` | `/api/v1/projects/:id` | Update a project |
| `DELETE` | `/api/v1/projects/:id` | Delete a project (and its tasks) |
| `POST` | `/api/v1/tasks/:projectId` | Add a task to a project |
| `PATCH` | `/api/v1/tasks/:id` | Update a task |
| `PATCH` | `/api/v1/tasks/:taskId/assign` | Assign a task to a team member |
| `DELETE` | `/api/v1/tasks/:id` | Delete a task |
| `POST` | `/api/v1/teamMembers/:projectId/invite` | Invite a member to your team |
| `GET` | `/api/v1/teamMembers/:projectId` | List your team members |

*All `/api/v1` routes require a valid JWT bearer token.*

---

## ⚙️ Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- A MongoDB instance (local or Atlas)
- A Hugging Face API key
- Google & GitHub OAuth app credentials (optional, for social login)
- A Gmail account for sending invitation emails (optional, for team invites)

### 1. Clone the repository
```bash
git clone https://github.com/Sherifassal10/AI-Agile-Project-Management-Tool.git
cd AI-Agile-Project-Management-Tool
```

### 2. Set up the backend
```bash
cd AI-Sprint-Backend-dev
npm install
```

Create a `.env` file with:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
HUGGINGFACE_API_KEY=your_huggingface_api_key
FRONT_URL=http://localhost:5173

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK=http://localhost:5000/auth/google/callback

GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
GITHUB_CALLBACK=http://localhost:5000/auth/github/callback

EMAIL_USER=your_gmail_address
EMAIL_PASS=your_gmail_app_password
```

Run the server:
```bash
npm run dev
```

### 3. Set up the frontend
```bash
cd ../ai-sprint-main
npm install
npm run dev
```

The app will be available at `http://localhost:5173`, connecting to the backend at `http://localhost:5000`.

---

## 🌱 Roadmap Ideas
- 🖱️ Drag-and-drop task movement across board columns
- 📊 Sprint velocity & burndown analytics
- 🔔 In-app real-time notifications
- 🌍 Multi-language support

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to open a pull request or start a discussion.

---

## 📄 License
This project is open for educational and personal use. Add a license file to define usage terms for others.
