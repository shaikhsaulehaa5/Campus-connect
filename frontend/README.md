# CampusConnect frontend

React + Vite student event discovery, registration, and registration history UI.

## Start

1. From this directory, run `npm install`.
2. Copy `.env.example` to `.env` if the API or student identity differs from the local defaults.
3. Start the FastAPI app from `backend` with `uvicorn app.main:app --reload`.
4. Run `npm run dev` and open the URL Vite prints (usually `http://localhost:5173`).

The browser calls the existing API routes at `/api/events`, `/api/events/{id}`, `/api/registrations`, and `/api/me/registrations`. Event fields beyond title, capacity, and status are shown when the backend provides them; otherwise the page uses friendly placeholders.
