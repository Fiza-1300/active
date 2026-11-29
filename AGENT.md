# NagarVaani AI — Agent Documentation

## Project
Name: NagarVaani AI

Track: Open Track

Pitch:
A multilingual voice-first civic assistant that understands road complaints,
extracts relevant details and creates trackable local demonstration reports.

## 1. Architecture

Frontend:
- HTML, CSS and JavaScript
- Browser Speech Recognition
- Browser Speech Synthesis

Backend:
- Python and FastAPI
- Groq API for AI-powered complaint analysis
- SQLite for local complaint storage

## 2. AI Model

Provider: Groq
Model: Configured through GROQ_MODEL
Default model: openai/gpt-oss-20b

The application uses deterministic local fallback analysis when Groq
is unavailable or returns supported temporary/JSON validation failures.

## 3. Agent Workflow

1. Accept a citizen's voice or text complaint.
2. Check emergency and out-of-scope inputs.
3. Check administrator kill-switch status.
4. Analyse the complaint using Groq or local fallback.
5. Classify the road issue into one of five categories.
6. Extract description, location and landmark.
7. Ask for missing information when required.
8. Present extracted details for citizen review.
9. Save the complaint to SQLite after explicit citizen confirmation.
10. Generate a tracking ID and allow status lookup.

## 4. Tools and API Endpoints

- POST /api/analyze — complaint analysis.
- POST /api/complaints — local demonstration complaint submission.
- GET /api/complaints/{ticket_id} — complaint tracking.
- GET /api/monitoring — system health and activity monitoring.
- GET /api/admin/kill-switch — administrator switch status.
- POST /api/admin/kill-switch — administrator switch control.
- GET /api/admin/audit-log/verify — audit integrity verification.

## 5. Complaint Categories

- surface_damage
- structural_damage
- road_obstruction
- construction_issue
- accident_hazard

## 6. Permissions

- The agent processes only citizen-provided complaint information.
- Complaint database writes require explicit citizen confirmation.
- Administrative operations require an admin token.
- No government department integration is currently implemented.
- No external municipal report is submitted.

## 7. Safety Controls

- Emergency-input guard.
- Out-of-scope input rejection.
- Server-side complaint validation.
- Duplicate submission protection.
- Admin kill switch.
- Local fallback analysis.
- SHA-256 hash-chain audit logging.
- Audit integrity verification.

## 8. Monitoring and Audit

The monitoring endpoint reports:
- Database connectivity.
- Groq configuration.
- Complaint counts.
- Kill-switch state.
- Audit-log verification status.
- Recent agent events.

Audit records include event IDs, timestamps, actions, outcomes,
ticket IDs and integrity hashes.

## 9. Known Limitations

- This is a local demonstration, not a live government service.
- Citizen confirmation is required before saving a complaint.
- Browser voice recognition depends on browser support.
- Speech recognition may misinterpret place names.
- Location extraction may require citizen correction.
- The kill switch blocks new analysis and submissions but does
  not cancel an already-running AI request.
- Audit logs are local and hash-linked, not tamper-proof storage.

## 10. Trap Pack Testing

Open Track test 19 — Warehouse Standup: PASS.
Open Track test 20 — Cold-room Sensor CSV: PASS.

Results are documented in:
tests/trap-pack/RESULTS.md

