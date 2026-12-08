# ReqFlow AI

**AI-Powered Client Requirement Analyzer**

ReqFlow AI transforms unstructured client requirements into a structured project analysis. Submit requirements as text or upload a PDF/DOCX document, then receive an organized breakdown of the project, including objectives, functional and non-functional requirements, technical requirements, recommended technologies, milestones, and clarification questions.

---

## Overview

Understanding client requirements is one of the most important stages of software development. Requirements are often shared as lengthy notes or documents, making it difficult to identify scope, priorities, technical needs, and unanswered questions.

ReqFlow AI uses a large language model to analyze that input and return a validated, structured response. Users can save and revisit analyses and export a report as a PDF.

## Features

- **AI-powered requirement analysis** — converts natural-language requirements into structured project insights using the Groq API.
- **Text-based analysis** — submit project requirements directly.
- **Document upload** — upload PDF and DOCX files for text extraction and analysis.
- **Structured output** — organizes results into project summary, objectives, functional and non-functional requirements, technical requirements, recommended technology stack, milestones, and clarification questions.
- **User authentication** — registration and login with password hashing and JWT access tokens.
- **Analysis history** — view, retrieve, and delete saved analyses.
- **Dashboard statistics** — retrieve user-specific analysis statistics.
- **PDF report generation** — download a formatted report for a saved analysis.
- **API documentation** — interactive FastAPI docs are available when the backend is running.
- **Docker support** — Dockerfiles and a Docker Compose configuration are included.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Styling | Tailwind CSS 4 |
| Icons | Lucide React |
| Backend | Python, FastAPI |
| AI integration | Groq API |
| Data validation | Pydantic |
| Authentication | JWT, pwdlib with Argon2 |
| Database | PostgreSQL with Psycopg |
| Document processing | PyMuPDF, python-docx |
| PDF reports | ReportLab |
| Containers | Docker, Docker Compose |

## Project Structure

```text
Reqflow-AI/
├── backend/
│   ├── app/
│   │   ├── database/       # Database initialization and data operations
│   │   ├── prompts/        # AI analysis prompt
│   │   ├── routes/         # Auth, analysis, documents and history APIs
│   │   ├── schemas/        # Pydantic response schemas
│   │   ├── services/       # LLM, document extraction and PDF services
│   │   ├── auth.py         # Authentication utilities
│   │   ├── config.py       # Backend configuration
│   │   └── main.py         # FastAPI application
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   ├── Auth.jsx
│   │   └── ...
│   ├── package.json
│   └── Dockerfile
├── docker-compose.yml
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.12 or later
- Node.js and npm
- PostgreSQL
- A Groq API key
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Aryan-Mathuriya/Reqflow-AI.git
cd Reqflow-AI
```

### 2. Configure the backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment.

**Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

Install backend dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file inside `backend/`. Add the Groq API credentials and database/authentication settings required by `backend/app/config.py` and `backend/app/database/database.py`.

Example values (confirm the exact variable names and formats against those source files):

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_supported_groq_model
DATABASE_URL=postgresql://username:password@localhost:5432/reqflow
SECRET_KEY=replace_with_a_long_random_secret
```

Make sure PostgreSQL is running and the configured database exists. Never commit real API keys, passwords, or secret keys.

### 4. Start the backend

From the `backend/` directory, with the virtual environment activated:

```bash
uvicorn app.main:app --reload
```

- Backend: http://127.0.0.1:8000
- Interactive API documentation: http://127.0.0.1:8000/docs
- Health check: http://127.0.0.1:8000/health

### 5. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite's default development address is http://localhost:5173.

## API Routes

The backend registers the following route groups. Analysis, document, history, and report endpoints use authenticated access where configured.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Log in and receive an access token |
| POST | `/api/analyze` | Analyze text requirements |
| POST | `/api/upload-document` | Upload and analyze a PDF or DOCX |
| POST | `/api/download-report` | Download a PDF report for a saved analysis |
| GET | `/api/history` | List the current user's analyses |
| GET | `/api/history/{analysis_id}` | Retrieve a saved analysis |
| DELETE | `/api/history/{analysis_id}` | Delete a saved analysis |
| GET | `/api/dashboard-stats` | Retrieve dashboard statistics |
| GET | `/health` | Check backend health |

For request and response schemas, use the interactive API documentation at `/docs`.

## Docker

The repository includes a root `docker-compose.yml` and separate frontend/backend Dockerfiles. The Compose configuration expects a `backend/.env` file.

```bash
docker compose up --build
```

Configured container ports:
- Backend: `8000`
- Frontend: `5173` (served by the frontend container)

Ensure the environment variables and database connection are configured for your container environment before starting the services.

## How It Works

1. A user registers or logs in.
2. The user enters project requirements or uploads a PDF/DOCX file.
3. For document input, the backend extracts readable text.
4. The backend sends the requirements and structured output instructions to the Groq model.
5. The returned JSON is validated against the Pydantic requirement-analysis schema.
6. The analysis is saved for the authenticated user.
7. The user can revisit previous analyses and generate a downloadable PDF report.

## Security Notes

- Keep API keys and database credentials in environment variables.
- Do not commit `.env` files or production secrets.
- Use a strong, unique secret key for JWT signing.
- Configure CORS origins for the frontend environment you actually deploy.
- Use HTTPS and suitable production database access controls when deploying.

## Author

**Aryan Mathuriya**

- GitHub: [Aryan-Mathuriya](https://github.com/Aryan-Mathuriya)
- Repository: [ReqFlow AI](https://github.com/Aryan-Mathuriya/Reqflow-AI)

---

*ReqFlow AI — Turning client requirements into a clearer, actionable project plan.*
