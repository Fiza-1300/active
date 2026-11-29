# 🎙️ NagarVaani AI
### Speak your problem. Get it reported.

A multilingual, voice-first AI assistant for reporting road damage and road safety issues.

## Overview

NagarVaani allows citizens to report road problems using Hindi, Hinglish or English. It uses AI to understand complaints, extract relevant details, classify road issues and generate tracking IDs.

**Note:** This is a local demonstration project. Complaints are stored in a local database and are not sent to government departments.

## Key Features

- Voice and text-based complaint reporting.
- Hindi, Hinglish and English support.
- AI-powered complaint analysis using Groq.
- Five complaint categories:
  - Surface Damage
  - Structural Damage
  - Road Obstruction
  - Construction Issue
  - Accident Hazard
- Automatic location and landmark extraction.
- Follow-up questions for missing information.
- Complaint submission and tracking IDs.
- Duplicate complaint protection.
- Emergency and out-of-scope input guardrails.
- Local fallback when AI services are unavailable.
- Admin-authenticated emergency kill switch.
- System monitoring dashboard.
- SHA-256 hash-chain audit logging and integrity verification.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| AI | Groq API |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Voice Input | Browser Speech Recognition |
| Voice Output | Speech Synthesis |
| Audit Logging | SHA-256 |

## Project Structure

```text
NagarVaani/
├── backend/
│   └── main.py
├── frontend/
│   └── index.html
├── traces/
│   └── agent.jsonl
├── .env
├── nagarvaani.db
└── README.md
```

## Installation

### 1. Clone the project

```bash
git clone YOUR_REPOSITORY_URL
cd NagarVaani
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install fastapi uvicorn groq python-dotenv pydantic
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=openai/gpt-oss-20b
NAGARVAANI_ADMIN_TOKEN=your_private_admin_token
```

Never upload `.env` or expose API keys and admin tokens.

### 5. Start the application

```bash
uvicorn backend.main:app --reload
```

### 6. Open NagarVaani

Frontend: http://127.0.0.1:8000

API documentation: http://127.0.0.1:8000/docs

Monitoring: http://127.0.0.1:8000/api/monitoring

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Frontend |
| GET | `/api/health` | Health check |
| GET | `/api/monitoring` | System monitoring |
| POST | `/api/analyze` | Analyze complaint |
| POST | `/api/complaints` | Submit complaint |
| GET | `/api/complaints/{ticket_id}` | Track complaint |
| GET | `/api/admin/kill-switch` | Check kill switch |
| POST | `/api/admin/kill-switch` | Update kill switch |
| GET | `/api/admin/audit-log/verify` | Verify audit log |

Admin endpoints require the `X-Admin-Token` header.

## Safety and Reliability

- Only supported road-related complaints are accepted.
- Emergency inputs are directed to local emergency services.
- Complaint submission requires citizen confirmation.
- Duplicate submissions are checked.
- AI failures can use local fallback analysis.
- Admin kill switch can pause analysis and submission.
- Audit records contain SHA-256 integrity hashes.

The audit mechanism provides tamper detection, not guaranteed tamper-proof storage.

## Demo Workflow

1. Select a language.
2. Speak or type a road complaint.
3. Review AI-extracted information.
4. Provide missing details when requested.
5. Confirm complaint submission.
6. Receive a tracking ID.
7. Track the complaint.
8. View system health and audit status.

## Project Limitations

- Currently designed as a local demonstration.
- No live government complaint submission integration.
- Location extraction may require citizen correction.
- Browser voice features depend on browser support and permissions.
- Audit logs are stored locally.

## Project Goal

To make civic road-problem reporting more accessible through multilingual voice interaction and AI-assisted complaint processing.

**NagarVaani AI — Speak your problem. Get it reported.**
