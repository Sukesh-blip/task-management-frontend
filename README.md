# AI-Powered Task Management Portal — Frontend

This is the frontend for a full-stack task management application built as part of an internship assignment for Future Transformation. It connects to a Spring Boot backend and lets users manage their tasks with the help of AI.

---

## Live URLs

- **Frontend:** https://task-management-frontend-phi-ten.vercel.app
- **Backend API:** https://task-management-backend-latest.onrender.com
- **Swagger Docs:** https://task-management-backend-latest.onrender.com/swagger-ui/index.html

---

## What it does

- Register and log in with JWT authentication
- View all your tasks in a clean dashboard
- Create, edit, delete tasks
- Update task status (TODO → IN PROGRESS → DONE)
- Use AI to auto-fill task description and priority from just a title
- Filter tasks by status
- Fully responsive dark UI

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React 18 |
| Build Tool | Vite |
| Styling | Tailwind CSS v3 |
| HTTP Client | Axios |
| Routing | React Router DOM |
| Deployment | Vercel |

---

## Project Structure
src/
├── api/
│   └── axios.js          # Axios instance with JWT interceptor
├── pages/
│   ├── Login.jsx          # Login page
│   ├── Register.jsx       # Register page
│   └── Dashboard.jsx      # Main task management page
├── App.jsx                # Routes and private route guard
└── main.jsx               # Entry point

---

## Key Features

### Authentication Flow
- Register with name, email, password
- Login returns a JWT token stored in localStorage
- All API calls automatically include the Bearer token
- Protected routes redirect to login if not authenticated

### Task Dashboard
- Stats cards showing total, TODO, IN PROGRESS, DONE counts
- Click any card to filter tasks by that status
- Inline status update via dropdown on each task card
- Edit and delete buttons on every task

### AI Task Generator
- Enter a task title and click ✨ AI Fill
- Backend calls Groq LLM and returns description + priority + effort
- Fields auto-populate in the form
- Graceful fallback if AI is unavailable

---

## Running Locally

**Prerequisites:** Node.js 18+

```bash
git clone https://github.com/Sukesh-blip/task-management-frontend
cd task-management-frontend
npm install
npm run dev
```

App runs at `http://localhost:5173`

---

## Environment Variables

Create `.env.production` in the root:
VITE_API_URL=https://task-management-backend-latest.onrender.com

For local development the app defaults to `http://localhost:8080`.

---

## Deployment

Deployed on Vercel with the following `vercel.json` for React Router support:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/" }
  ]
}
```

---

## Assumptions

- Users are authenticated via JWT — no session cookies
- All task data is scoped to the logged-in user
- AI generation is optional — tasks work fine without it
