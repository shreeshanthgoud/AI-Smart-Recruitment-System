# AI Powered Smart Recruitment System

A full-stack web application that uses a Large Language Model (LLM) to turn unstructured resumes into structured, searchable candidate data, helping recruiters screen applicants faster and more consistently.

> **Note:** Items marked `TODO` are placeholders. Replace them with the details of your actual implementation before publishing.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [API Endpoints](#api-endpoints)
- [Testing](#testing)
- [Design Decisions](#design-decisions)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Problem Statement

Manual resume screening is slow and inconsistent because resumes arrive in many formats and layouts. This project automates the first step: it extracts key candidate information (name, skills, experience, education) from a resume and stores it in a structured form that recruiters can search and review.

## Features

- Upload resumes and extract structured data automatically using an LLM
- Prompt engineering for consistent, JSON-formatted output
- Schema validation of LLM responses with Pydantic, including retry on invalid output
- RESTful API built with FastAPI
- Flexible document storage in MongoDB Atlas
- React-based frontend for uploading resumes and viewing candidate profiles
- Unit tests with PyTest
- `TODO`: add any other features you built (candidate search, job matching, authentication, etc.)

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python, FastAPI, Pydantic |
| Database | MongoDB Atlas |
| LLM | DeepSeek via OpenRouter API |
| Testing | PyTest |
| Version control | Git, GitHub (pull request reviews) |

## System Architecture

```
React UI  ->  FastAPI REST API  ->  Text extraction  ->  Prompt + LLM API (OpenRouter)
                                                              |
React UI  <-  FastAPI response  <-  MongoDB Atlas  <-  Pydantic validation
```

1. The recruiter uploads a resume from the React frontend.
2. The frontend sends it to a FastAPI endpoint.
3. The backend extracts the raw text from the file. `TODO: name the library you used`
4. The text is inserted into a structured prompt that asks the LLM for specific fields as JSON.
5. The backend calls the LLM through OpenRouter.
6. The response is parsed and validated against a Pydantic schema. Invalid output triggers a retry.
7. The validated data is stored in MongoDB Atlas.
8. The API returns the structured profile as JSON to the frontend.

## Project Structure

`TODO: adjust to match your repository.`

```
.
├── backend/
│   ├── app/
│   │   ├── main.py          # FastAPI app entry point
│   │   ├── routes/          # API route handlers
│   │   ├── models/          # Pydantic schemas
│   │   ├── services/        # LLM + resume parsing logic
│   │   └── database.py      # MongoDB connection
│   ├── tests/               # PyTest unit tests
│   └── requirements.txt
├── frontend/
│   ├── src/
│   └── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- A MongoDB Atlas cluster
- An OpenRouter API key

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Backend setup

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file (see [Environment Variables](#environment-variables)), then start the server:

```bash
uvicorn app.main:app --reload
```

The API runs at `http://localhost:8000`. Interactive docs are available at `http://localhost:8000/docs`.

### 3. Frontend setup

```bash
cd frontend
npm install
npm start
```

The app runs at `http://localhost:3000`.

## Environment Variables

Create a `.env` file in the `backend/` directory. **Never commit this file.** Add it to `.gitignore`.

```env
OPENROUTER_API_KEY=your_openrouter_api_key
MONGODB_URI=your_mongodb_atlas_connection_string
DB_NAME=recruitment_db
```

## API Endpoints

`TODO: replace with your real routes.`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/upload` | Upload a resume and return extracted, validated data |
| `GET` | `/candidates` | List all stored candidate profiles |
| `GET` | `/candidates/{id}` | Get a single candidate profile |
| `DELETE` | `/candidates/{id}` | Delete a candidate profile |

**Example response**

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "skills": ["Python", "FastAPI", "SQL"],
  "experience": [
    { "role": "Software Intern", "company": "ABC Corp", "duration": "6 months" }
  ],
  "education": [
    { "degree": "B.Tech CSE", "institution": "XYZ University", "year": 2027 }
  ]
}
```

## Testing

Run the unit tests from the `backend/` directory:

```bash
pytest
```

LLM output is non-deterministic, so tests check properties (valid JSON, required fields present, schema compliance) instead of exact text.

## Design Decisions

- **FastAPI:** async support, automatic request validation with Pydantic, and auto-generated API docs.
- **MongoDB:** resumes vary widely in structure, so a flexible document schema fits better than fixed SQL tables.
- **Pydantic validation:** LLM responses can be malformed or incomplete, so every response is validated before it is stored.
- **Prompt design:** the prompt specifies a strict JSON schema and uses a low temperature for consistent extraction.
- **Secrets management:** API keys and connection strings are read from environment variables and never hardcoded.

## Future Improvements

- Add Retrieval-Augmented Generation (RAG): embed resumes and job descriptions and rank candidates by semantic similarity
- Add authentication and role-based access control for sensitive candidate data
- Process slow LLM calls with background tasks and caching
- Add CI/CD (GitHub Actions) to run tests and deploy automatically
- Build an evaluation set to measure extraction accuracy
- Containerize with Docker and deploy to a cloud platform such as Azure

## Author

**Koyyada Shreeshanth**
B.Tech CSE (AIML), Manav Rachna University

- Email: shreeshanthgoud@gmail.com
- GitHub: `TODO: add your profile link`
- LinkedIn: `TODO: add your profile link`
