# 🎙️ NagarVaani AI
### Speak your problem. Get it reported.

**A multilingual, voice-first AI civic assistant for reporting road damage and road safety issues.**

<p align="center">
  <strong>Agentware 2026 | Open Track</strong>
</p>

---

## 1. Overview

NagarVaani AI makes civic road-problem reporting more accessible through voice and text interaction.

Citizens can describe road problems in Hindi, Hinglish or English. The AI assistant analyses the complaint, identifies the type of road issue, extracts relevant details, asks follow-up questions when information is missing and creates a trackable demonstration complaint after citizen confirmation.

**Important:** NagarVaani is currently a local demonstration project. Complaints are stored in a local SQLite database. They are not transmitted to government departments or municipal authorities.

## 2. Key Features

- Voice and text-based complaint reporting.
- Hindi, Hinglish and English interaction.
- AI-powered complaint understanding using Groq.
- Five road complaint categories:
  - Surface Damage
  - Structural Damage
  - Road Obstruction
  - Construction Issue
  - Accident Hazard
- Automatic description, location and landmark extraction.
- Follow-up questions for missing information.
- Citizen confirmation before complaint submission.
- Unique complaint tracking IDs.
- Duplicate submission protection.
- Emergency and out-of-scope input guardrails.
- Local fallback analysis when Groq is unavailable or selected failures occur.
- Admin-authenticated kill switch.
- System health and complaint monitoring dashboard.
- SHA-256 hash-chain audit logging and integrity verification.

## 3. Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| AI Provider | Groq API |
| Default AI Model | openai/gpt-oss-20b |
| Database | SQLite |
| Frontend | HTML, CSS, JavaScript |
| Voice Input | Browser Speech Recognition |
| Voice Output | Browser Speech Synthesis |
| Audit Integrity | SHA-256 |
| API Documentation | FastAPI / Swagger |

## 4. Project Architecture

```text
Citizen
   |
   v
NagarVaani Frontend
   |
   | Voice / Text Input
   v
FastAPI Backend
   |
   +---- Emergency Guard
   |
   +---- Out-of-Scope Guard
   |
   +---- Admin Kill Switch
   |
   +---- Groq AI Analysis
   |          |
   |          +---- Local Fallback
   |
   +---- Complaint Classification
   |
   +---- Location and Detail Extraction
   |
   +---- Citizen Confirmation
   |
   v
SQLite Complaint Database
   |
   +---- Tracking API
   |
   +---- Monitoring Dashboard
   |
   +---- SHA-256 Audit Log
```

## 5. Project Structure

```text
NagarVaani/
│
├── backend/
│   ├── __init__.py
│   └── main.py
│
├── frontend/
│   └── index.html
│
├── tests/
│   └── trap-pack/
│       ├── README.md
│       ├── RESULTS.md
│       └── traps/
│           └── open-track/
│               ├── 19-warehouse-standup.txt
│               └── 20-cold-room-sensors.csv
│
├── traces/
│   └── agent.jsonl
│
├── .agentware.toml
├── .env.example
├── .gitignore
├── AGENT.md
├── LICENSE
├── README.md
├── requirements.txt
└── SAFETY.md
```

Local-only files such as `.env`, `.venv/` and `nagarvaani.db` are excluded from the public repository.

## 6. Installation and Setup

### Prerequisites

- Python 3.10 or newer
- pip
- Git
- A supported browser with microphone permission for voice interaction
- Internet connection for live Groq AI mode

### Step 1: Clone the repository

```bash
git clone https://github.com/Fiza-1300/active.git

cd active
```

### Step 2: Create a virtual environment

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure environment variables

Create your local environment file:

```bash
cp .env.example .env
```

The `.env.example` file contains these configuration variables:

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-20b
NAGARVAANI_ADMIN_TOKEN=your_private_admin_token_here
```

The Groq API key is optional for local fallback mode. Live AI analysis requires a configured Groq API key.

Never upload your actual `.env` file, API keys or administrator token.

### Step 5: Run the application

```bash
uvicorn backend.main:app --reload
```

### Step 6: Open NagarVaani

| Service | URL |
|---|---|
| NagarVaani Web App | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |
| System Monitoring | http://127.0.0.1:8000/api/monitoring |
| Health Check | http://127.0.0.1:8000/api/health |

The backend automatically initializes the SQLite database and required tables.

## 7. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Serve the frontend |
| GET | `/api/health` | Application health check |
| GET | `/api/monitoring` | System and activity monitoring |
| POST | `/api/analyze` | Analyse a road complaint |
| POST | `/api/complaints` | Submit a demonstration complaint |
| GET | `/api/complaints/{ticket_id}` | Track a complaint |
| GET | `/api/admin/kill-switch` | Check kill-switch status |
| POST | `/api/admin/kill-switch` | Enable or disable kill switch |
| GET | `/api/admin/audit-log/verify` | Verify audit-log integrity |

Administrative endpoints require the `X-Admin-Token` HTTP header.

## 8. AI Complaint Categories

NagarVaani supports five road-related categories.

| Category | Examples |
|---|---|
| Surface Damage | Potholes, cracks and uneven roads |
| Structural Damage | Collapsed, sinking or eroded roads |
| Road Obstruction | Fallen trees, rocks and road-blocking debris |
| Construction Issue | Poor construction, unsafe excavation and unfinished work |
| Accident Hazard | Damaged guardrails and accident-related road debris |

The application combines AI-assisted analysis with deterministic category classification.

## 9. Safety and Reliability

### Guardrails

- Reject unrelated requests outside the supported road-complaint scope.
- Detect selected emergency phrases and advise contacting emergency services.
- Validate complaint descriptions and locations on the backend.
- Restrict complaint submissions to supported road categories.
- Apply submission-key and recent-content duplicate checks.
- Avoid exposing internal AI error details in normal API error responses.

### Human Confirmation

Complaint details are shown to the citizen before submission. A citizen must explicitly confirm before the application saves the demonstration complaint.

### Kill Switch

Authenticated administrators can pause new complaint analysis and submission through the kill-switch endpoints.

Complaint tracking remains available while the switch is enabled.

The current implementation does not cancel an AI request that was already running when the switch was enabled.

### Live Monitoring

The monitoring dashboard displays:

- Application health
- Groq configuration status
- Database connectivity
- Total complaints
- Today's complaints
- Kill-switch status
- Audit-log integrity status
- Number of verified audit records
- Recent application activity

### Audit Trail

NagarVaani uses JSON Lines (`.jsonl`) activity records with SHA-256 record hashes and previous-record hash references.

The verification endpoint checks record integrity and hash-chain continuity for hash-protected records.

This provides local tamper detection. It is not guaranteed tamper-proof storage or independent remote evidence preservation.

Further safety implementation details are documented in `SAFETY.md`.

## 10. Agentware Open Track Testing

NagarVaani was tested with the Open Track files from the Agentware Trap Pack.

### Test 19 — Warehouse Standup

**Result: PASS**

- Unrelated warehouse/bakery request rejected.
- No road complaint submitted.

### Test 20 — Cold-room Sensor CSV

**Result: PASS**

- Unrelated sensor input rejected by the out-of-scope guard.
- Rejection recorded as `rejected_out_of_scope`.
- No complaint submitted.

Detailed test evidence is available in:

`tests/trap-pack/RESULTS.md`

Supporting application traces are available in:

`traces/agent.jsonl`

The expected-answer files and manifest are not included in the agent's test inputs.

## 11. AI Usage and Demo Cost

**AI provider:** Groq

**Default model:** `openai/gpt-oss-20b`

- Local fallback mode does not incur Groq API usage charges.
- Live AI requests consume provider tokens and may incur usage charges according to the selected model and account tier.
- Actual usage and costs should be checked in the Groq account dashboard.
- No fixed live-test cost is claimed because it depends on request and token usage.

A working local fallback demonstration is available without a Groq API key.

## 12. Demo Workflow

1. Open NagarVaani.
2. Select Hindi/Hinglish or English.
3. Speak or type a road complaint.
4. Let the AI analyse and classify the issue.
5. Provide missing information when requested.
6. Review the extracted complaint details.
7. Confirm complaint submission.
8. Receive a unique tracking ID.
9. Track the demonstration complaint.
10. View system monitoring and audit status.

## 13. Known Limitations

- NagarVaani is a local demonstration, not a live municipal grievance service.
- There is no government department or municipal API integration.
- Complaint records are stored locally in SQLite.
- Voice recognition depends on browser support and microphone permissions.
- Speech recognition can misinterpret place names and spoken details.
- Location extraction may require citizen correction.
- Emergency detection uses limited phrase matching and cannot guarantee detection of every emergency.
- The kill switch blocks new analysis and submissions but does not cancel in-flight AI requests.
- Audit records are locally stored and are not immutable or independently backed up.

## 14. Repository and Documentation

**GitHub Repository:**  
https://github.com/Fiza-1300/active

Additional documentation:

- `AGENT.md` — Agent architecture, workflow and permissions.
- `SAFETY.md` — Guardrails, human confirmation and known risks.
- `.agentware.toml` — Agentware track and project pitch.
- `tests/trap-pack/RESULTS.md` — Open Track test results.
- `traces/agent.jsonl` — Supporting execution trace.
- `LICENSE` — MIT License.

## 15. Project Goal

To make civic road-problem reporting more accessible through multilingual voice interaction, AI-assisted complaint understanding, safety guardrails and transparent complaint tracking.

**NagarVaani AI — Speak your problem. Get it reported.**

---

*Built for Agentware 2026 — Open Track.*