# MERN Task Manager

A lightweight full‑stack task manager built with the MERN stack (MongoDB, Express, React, Node.js). It lets users create, view, update (status only), and delete tasks through a single‑page web application.

## Project Overview

A lightweight full‑stack task manager for individuals and small teams. Users can add tasks with a title and description, view all tasks, update a task's status between Pending / In Progress / Completed, and delete tasks. Data is stored in MongoDB and accessed through a REST API exposed by Express.

## Features

- **Add a task** – form inputs for title and description; POST to `/api/tasks`.
- **View tasks** – GET `/api/tasks` returns all tasks sorted newest‑first.
- **Update status** – PUT `/api/tasks/:id` with `{status}` to move between *Pending*, *In Progress*, *Completed*.
- **Delete task** – DELETE `/api/tasks/:id` removes the task after browser confirmation.
- **Due date support** – `dueDate` field exists in the database but has no UI control yet.
- **Responsive UI** – plain CSS with media queries for mobile.
- **Basic error handling** – network errors surface as messages; server logs failures.

## Tech Stack

| Layer      | Technology                                                                 |
|------------|-----------------------------------------------------------------------------|
| Frontend  | React 19, Vite, JSX, CSS modules                                            |
| Backend   | Node.js, Express 5, CORS, dotenv                                           |
| Database  | MongoDB (mongosose) via Mongoose                                          |
| Styling   | Custom CSS (no framework)                                                  |

## Architecture

```
[React Frontend] ──fetch──► [Express Server] ──mongoose──► [MongoDB]
```

- Frontend calls `http://localhost:5000/api/tasks` on every page load and on button clicks.
- Routes (`/api/tasks`, `/api/tasks/:id`) live in `backend/routes/taskRoutes.js`.
- Each route uses Mongoose to interact with the `tasks` collection.
- Authentication is intentionally omitted; data is shared across clients.

## Installation

1. Clone the repository (or copy the folders):

   ```bash
   git clone <repo-url>
   cd mern-task-manager
   ```

2. Move into the two directories:

   ```bash
   cd frontend
   cd ../backend
   ```

3. Install dependencies inside each directory:

   ```bash
   # Frontend
   npm install

   # Backend
   npm install
   ```

4. Create a `.env` file in the project root (or add entries to `.env.example`). See **Environment Variables** below.

## Environment Variables

Create a `.env` file in the project root (or add entries to `.env.example`). Required variable:

| Variable            | Description                                                                                              |
|---------------------|----------------------------------------------------------------------------------------------------------|
| `MONGO_URI`         | Connection string for MongoDB. Example: `mongodb+srv://savirigapumuralisai05_db_user:M8oNWKg1TUGkfnUCC@taskmanagercluster.pgmlt3a.mongodb.net/taskmanager?retryWrites=true&w=majority` |

No other secrets are required for this demo.

## Running

### Backend (Node/Express)

```bash
cd backend
npm start          # starts on port 5000
# or for development with auto‑reload:
npm run dev        # uses nodemon
```

The server will attempt to connect to MongoDB. If the URI is invalid it exits with code 1.

### Frontend (Vite/React)

```bash
cd frontend
npm run dev       # starts Vite dev server on http://localhost:5173
```

Open `http://localhost:5173` in your browser.

## CRUD Testing

Verify the endpoints with `curl` or Postman.

### Create a task

```bash
curl -X POST http://localhost:5000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Test Task","description":"First task"}'
```

Expected response: HTTP 201 with the created task object.

### List tasks

```bash
curl http://localhost:5000/api/tasks
```

Returns an array of task objects sorted newest‑first.

### Update status

```bash
curl -X PUT http://localhost:5000/api/tasks/<ID> \
  -H "Content-Type: application/json" \
  -d '{"status":"In Progress"}'
```

### Delete task

```bash
curl -X DELETE http://localhost:5000/api/tasks/<ID>
```

(Requires prior confirmation in the UI.)

> **Note:** Current implementation only supports updating the `status` field via PUT. Other fields (priority, dueDate) are not sent by the frontend and therefore fall back to defaults.

## Screenshots

Screenshots of the application UI are not embedded in this README. When ready, place images in a `screenshots/` folder and reference them, e.g.:

```markdown
![Home page](screenshots/home.png)
```

## Limitations

- **No user authentication** – all tasks are globally visible.
- **Status editing** – only the `status` field can be changed via PUT; no ability to edit title, description, priority, or due date.
- **Missing UI controls** – `dueDate`, search, filtering/sorting, pagination, categories/tags, and email reminders are absent.
- **Database connection timing** – the server may crash before connecting to MongoDB if the URI is wrong.
- **Input validation** – basic check for empty title; no validation of `priority` enum or `dueDate` format.
- **CORS** enabled only for the `/api/tasks` prefix; other routes inherit default settings.
- **No dark mode** – fixed light theme.
- **Development tools** – `nodemon` is used only in the backend dev script; frontend uses Vite without hot module replacement.

These gaps define the current scope of the prototype and guide future feature prioritization.
