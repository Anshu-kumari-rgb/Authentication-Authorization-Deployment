# Authentication-Authorization-Deployment
The final part secures the application and deploys it
# Task Management System

A complete MERN stack app: admins create and assign tasks, employees track and complete the
tasks assigned to them. JWT auth (httpOnly cookies), bcrypt password hashing, and role-based
protected routes on both the API and the client.

## Technologies

- React (Vite) + React Router + Axios
- Node.js + Express
- MongoDB Atlas + Mongoose
- JWT (jsonwebtoken) + bcrypt (bcryptjs)

## Features

**Authentication**
- Register (as Admin or Employee)
- Login (issues an httpOnly JWT cookie)
- Logout (clears the cookie server-side)

**Dashboard** — a three-lane board (Pending / In Progress / Completed)
- Create Task *(admin)*
- Update Task *(admin: any field · employee: status only, on their own tasks)*
- Delete Task *(admin)*
- Mark Complete *(admin or the assignee)*

**User Roles**
- **Admin** — creates tasks, assigns them to any user, edits/deletes any task, sees the whole board
- **Employee** — sees only tasks assigned to them, can update status / mark complete

## Task Schema

```js
{
  title,
  description,
  priority,      // "low" | "medium" | "high"
  dueDate,
  status,        // "pending" | "in-progress" | "completed"
  assignedTo     // ref -> User
}
```

## Folder Structure

```
Part-4-Full-Stack-MERN-App
├── client
│   └── src
│       ├── api/            # axios instance + auth/task API calls
│       ├── components/     # Navbar, ProtectedRoute, TaskCard, TaskForm, Modal
│       ├── context/        # AuthContext (global auth state)
│       ├── pages/          # Login, Register, Dashboard, NotFound
│       ├── App.jsx
│       └── main.jsx
└── server
    ├── config/              # MongoDB Atlas connection
    ├── controllers/         # authController, taskController
    ├── middleware/          # authMiddleware (JWT + roles), errorMiddleware
    ├── models/               # User, Task
    ├── routes/               # authRoutes, taskRoutes
    └── server.js
```

## Getting Started

### 1. Backend

```bash
cd server
npm install
cp .env.example .env
```

Fill in `.env`:

```env
MONGO_URI=mongodb+srv://<user>:<pass>@cluster0.xxxxx.mongodb.net/taskdb?retryWrites=true&w=majority
PORT=5000
JWT_SECRET=some_long_random_string
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

```bash
npm run dev
```

### 2. Frontend

```bash
cd client
npm install
cp .env.example .env
```

```env
VITE_API_URL=http://localhost:5000/api
```

```bash
npm run dev
```

Visit `http://localhost:5173`, register an **Admin** account to create and assign tasks, and
register one or more **Employee** accounts to see the assignment flow end to end.

## API Reference

Base URL: `/api`

### Auth (`/api/auth`)

| Method | Endpoint    | Access        | Description                          |
|--------|-------------|---------------|----------------------------------------|
| POST   | `/register` | Public        | Create an account, sets auth cookie   |
| POST   | `/login`    | Public        | Log in, sets auth cookie              |
| POST   | `/logout`   | Public        | Clears the auth cookie                |
| GET    | `/me`       | Authenticated | Get the current user                  |
| GET    | `/users`    | Admin         | List all users (for the assign dropdown) |

### Tasks (`/api/tasks`)

| Method | Endpoint          | Access                          | Description                                  |
|--------|-------------------|----------------------------------|-----------------------------------------------|
| GET    | `/`                | Authenticated                    | List tasks (admin: all, employee: own only)  |
| GET    | `/:id`             | Authenticated                    | Get a single task                            |
| POST   | `/`                | Admin                            | Create + assign a task                       |
| PATCH  | `/:id`             | Admin (any field) / Owner (status only) | Update a task                        |
| PATCH  | `/:id/complete`    | Admin or assignee                | Mark a task completed                        |
| DELETE | `/:id`             | Admin                            | Delete a task                                |

All responses follow `{ success, data }` on success or `{ success: false, message }` on error.

## Security Notes

- Passwords are hashed with bcrypt before being saved (`User.pre("save")` hook) — plaintext
  passwords are never stored, and the field is excluded from queries by default (`select: false`).
- JWTs are stored in an **httpOnly** cookie, so they aren't accessible to client-side JS (mitigates
  XSS token theft). `withCredentials: true` on the Axios instance ships the cookie with every request.
- `protect` middleware verifies the JWT on every task/auth-me/users request; `authorize(...roles)`
  layers role checks on top (e.g. only `admin` can hit `POST /tasks`).
- The React `ProtectedRoute` component mirrors this on the client: unauthenticated users are
  redirected to `/login`, and role-gated routes redirect elsewhere if the role doesn't match.

## Design

The client uses a dark "ops console" visual identity — tasks render as ticket stubs with a
colored priority stripe and a monospace due-date/assignee readout, grouped into a three-lane
board instead of a plain list, evoking a dispatch/status board rather than a generic admin panel.

## Learning Goals

- JWT Authentication
- Protected Routes (API middleware + React route guards)
- Password Encryption (bcrypt)
- REST API design
- MongoDB Atlas
- Responsive UI

