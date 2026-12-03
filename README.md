# 🎓 CampusConnect – Campus Event Management Platform

**Discover. Connect. Participate.**

CampusConnect is a web-based campus event management platform designed to help students discover campus events and register for them through a simple, user-friendly interface.

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Live Demo](#-live-demo)
3. [Key Features](#-key-features)
4. [Technology Stack](#-technology-stack)
5. [Project Architecture](#-project-architecture)
6. [Project Folder Structure](#-project-folder-structure)
7. [Installation and Setup](#-installation-and-setup)
8. [Environment Variables](#-environment-variables)
9. [Running the Project Locally](#-running-the-project-locally)
10. [API Documentation](#-api-documentation)
11. [Deployment](#-deployment)
12. [Future Improvements](#-future-improvements)
13. [Author](#-author)

---

## 📌 Project Overview

CampusConnect is a campus event management platform developed to make it easier for students to discover and participate in events organized within their college campus.

Students can access the platform through a web interface, explore available campus events, and register for events conveniently.

The project combines a React-based frontend, a Python FastAPI backend, and Supabase for database services.

### 🎯 Project Objectives

- Provide a centralized platform for discovering campus events.
- Simplify the event registration process.
- Create an easy-to-use and accessible web interface.
- Connect the frontend and backend through REST APIs.
- Use cloud deployment services to make the application accessible online.

---

## 🌐 Live Demo

Explore the deployed CampusConnect application:

**🚀 Live Website:**  
https://campus-connect-five-dusky.vercel.app/

**💻 GitHub Repository:**  
https://github.com/shaikhsaulehaa5/Campus-connect

**⚙️ Backend API:**  
https://campusconnect-backend-ze03.onrender.com

**📖 API Documentation:**  
https://campusconnect-backend-ze03.onrender.com/docs

---

## ✨ Key Features

CampusConnect provides the following functionality:

- 🎓 **Campus Event Platform:** A dedicated platform for campus-related events.
- 🔍 **Event Discovery:** Students can explore campus events through the web interface.
- 📝 **Event Registration:** Students can register for available events.
- 💻 **User-Friendly Interface:** A React-based interface designed for convenient navigation.
- 🔗 **API Integration:** The frontend communicates with the backend through FastAPI endpoints.
- ☁️ **Cloud Deployment:** The application is deployed using Vercel and Render.

---

## 🛠️ Technology Stack

CampusConnect uses the following technologies:

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| Vite | Frontend development and build tooling |
| Python | Backend programming language |
| FastAPI | Backend API development |
| Supabase | Database and backend data services |
| Git | Version control |
| GitHub | Source code hosting |
| Vercel | Frontend deployment |
| Render | Backend deployment |

### Frontend
- React.js
- Vite
- JavaScript
- CSS

### Backend
- Python
- FastAPI
- Uvicorn

### Database
- Supabase

### Deployment and Version Control
- Git and GitHub
- Vercel
- Render

---

## 🏗️ Project Architecture

CampusConnect follows a frontend-backend architecture in which the frontend communicates with the backend through API requests.

### How It Works

1. **Frontend (React + Vite):** Provides the user interface through which students interact with the platform.
2. **Backend (Python + FastAPI):** Handles API requests and processes communication between the frontend and database services.
3. **Database (Supabase):** Provides database services for storing and accessing application data.
4. **Deployment:** Vercel hosts the frontend, while Render hosts the backend API.

### Architecture Diagram

```text
             👩‍🎓 STUDENT
                  |
                  v
          +----------------+
          |   React.js     |
          |   Frontend     |
          |   (Vite)       |
          +----------------+
                  |
                  | HTTP / API Requests
                  v
          +----------------+
          |    FastAPI     |
          | Python Backend |
          |    (Render)    |
          +----------------+
                  |
                  | Database Operations
                  v
          +----------------+
          |    Supabase    |
          |    Database    |
          +----------------+

          Deployment:

          Frontend  -> Vercel
          Backend   -> Render
          Source    -> GitHub
```

---

## 📁 Project Folder Structure

The project is organized into separate folders for the frontend, backend, database, and design resources.

```text
Campus-connect/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── styles.css
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── routes.py
│   │   └── supabase_client.py
│   └── requirements.txt
│
├── database/
│   └── schema.sql
│
├── design/
│   └── Design resources and documentation
│
├── .gitignore
└── README.md
```

**Folder Description:**

| Folder/File | Description |
|---|---|
| `frontend/` | Contains the React application and frontend resources. |
| `frontend/src/` | Contains the main React components and styles. |
| `backend/` | Contains the Python FastAPI backend. |
| `backend/app/` | Contains the API application and related modules. |
| `database/` | Contains database-related SQL files. |
| `design/` | Contains project design resources and documentation. |
| `.gitignore` | Specifies files and folders Git should ignore. |
| `README.md` | Provides project documentation. |

---

## ⚙️ Installation and Setup

Follow these instructions to run CampusConnect on your local machine.

### Prerequisites

Make sure you have installed:

- [Python](https://www.python.org/downloads/)
- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/)
- A code editor such as [Visual Studio Code](https://code.visualstudio.com/)

### Step 1: Clone the Repository

Open PowerShell and run:

```powershell
git clone https://github.com/shaikhsaulehaa5/Campus-connect.git
```

Navigate into the project directory:

```powershell
cd Campus-connect
```

### Step 2: Set Up the Backend

Navigate to the backend directory:

```powershell
cd backend
```

Install the required Python packages:

```powershell
py -m pip install -r requirements.txt
```

### Step 3: Set Up the Frontend

Open another PowerShell terminal and navigate to the project frontend:

```powershell
cd Campus-connect/frontend
```

Install the frontend dependencies:

```powershell
npm install
```

### Step 4: Configure Environment Variables

Create the required environment files and configure your local settings.

Refer to the [Environment Variables](#-environment-variables) section.

---

## 🔐 Environment Variables

CampusConnect uses environment variables to configure connections and application settings.

**Important:** Never upload private credentials, passwords, API secrets, or `.env` files to GitHub.

### Frontend Configuration

Create a `.env` file inside the `frontend/` directory.

Example configuration:

```env
VITE_API_BASE_URL=http://localhost:8000
VITE_USER_ID=your-user-id
VITE_USER_EMAIL=your-email
```

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Base URL of the backend API. |
| `VITE_USER_ID` | User ID configuration. |
| `VITE_USER_EMAIL` | User email configuration. |

For local development, the API base URL points to the local FastAPI server.

For the deployed application, configure the appropriate deployed backend URL in Vercel.

### Backend Configuration

Create a `.env` file inside the `backend/` directory.

Configure the Supabase connection variables required by the backend.

The exact variable names should match those referenced in:

```text
backend/app/supabase_client.py
```

Add your own Supabase project credentials locally.

**Security Guidelines:**

- Do not commit `.env` files.
- Do not expose Supabase secret or service-role keys.
- Never hardcode private credentials in source code.
- Use environment variables in deployment platforms.
- Keep sensitive configuration private.

---

## ▶️ Running the Project Locally

CampusConnect requires the frontend and backend servers to run separately during local development.

### 1. Start the Backend Server

Open PowerShell:

```powershell
cd Campus-connect/backend
```

Install dependencies if you have not already:

```powershell
py -m pip install -r requirements.txt
```

Start the FastAPI server:

```powershell
py -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

The backend will be available at:

http://127.0.0.1:8000

### 2. Access Backend API Documentation

Open the following URL in your browser:

http://127.0.0.1:8000/docs

This opens the interactive FastAPI Swagger documentation.

### 3. Start the Frontend Server

Open a second PowerShell terminal:

```powershell
cd Campus-connect/frontend
```

Start the Vite development server:

```powershell
npm run dev
```

Vite will display a local development URL, usually:

http://localhost:5173

Open the displayed URL in your browser to access CampusConnect.

---

## 📖 API Documentation

CampusConnect uses FastAPI to provide backend API functionality.

FastAPI automatically generates interactive API documentation using Swagger UI.

**Live API Documentation:**

https://campusconnect-backend-ze03.onrender.com/docs

**Backend API Base URL:**

https://campusconnect-backend-ze03.onrender.com

The documentation allows developers to explore available API endpoints and test supported requests.

---

## ☁️ Deployment

CampusConnect is deployed using GitHub, Vercel, and Render.

### 1. GitHub – Source Code Management

GitHub is used to store and manage the project's source code.

Repository:

https://github.com/shaikhsaulehaa5/Campus-connect

Git is used to track changes and push updates to the repository.

### 2. Vercel – Frontend Deployment

The React frontend is deployed using Vercel.

Live Website:

https://campus-connect-five-dusky.vercel.app/

Vercel builds and hosts the frontend application.

The frontend environment variables are configured through the Vercel project settings.

### 3. Render – Backend Deployment

The Python FastAPI backend is deployed using Render.

Backend URL:

https://campusconnect-backend-ze03.onrender.com

Render hosts the backend API and makes it accessible to the deployed frontend.

### Deployment Architecture

```text
         GitHub Repository
                |
         +------+------+
         |             |
         v             v
       Vercel        Render
         |             |
         v             v
      Frontend       Backend
      (React)        (FastAPI)
         |             |
         +------ API --+
                |
                v
             Supabase
```

---

## 🚀 Future Improvements

The following features could be considered for future versions of CampusConnect:

- 🔐 Student authentication and account management.
- 📅 Event calendar and schedule management.
- 🔔 Notifications and event reminders.
- 🏷️ Event categories and advanced search filters.
- 👨‍💼 Dedicated event management dashboard.
- 📊 Event participation and registration analytics.
- 📱 Improved mobile responsiveness.
- ⭐ Student feedback and event ratings.

These are potential future enhancements and are not claimed as currently implemented features.

---

## 👩‍💻 Author

**Sauleha Fatema Ashfaque Ahmad Shaikh**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Data Science

### Project

**CampusConnect – Campus Event Management Platform**

GitHub:  
https://github.com/shaikhsaulehaa5/Campus-connect

Live Project:  
https://campus-connect-five-dusky.vercel.app/

---

<p align="center">
  🎓 <b>CampusConnect</b>
  <br>
  <i>Discover. Connect. Participate.</i>
  <br><br>
  Made with ❤️ as a student project.
</p>
