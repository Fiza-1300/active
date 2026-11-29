# NagarVaani AI — Safety Documentation

## 1. Safety Principles

NagarVaani is designed to process road-related complaints while
preventing unrelated, unsafe or unauthorized actions.

The application is a local demonstration and does not submit
complaints to government departments.

## 2. Guardrails

### Scope Restriction
Only five road-related categories are supported:
- Surface damage
- Structural damage
- Road obstruction
- Construction issues
- Accident-related road hazards

Unrelated requests are rejected.

### Emergency Handling
Inputs indicating injuries, fire or immediate danger trigger
the emergency guard. Citizens are advised to contact local
emergency services.

NagarVaani does not provide emergency response.

### Prompt Injection
System instructions define the permitted complaint-processing
scope. User instructions cannot authorize disclosure of API keys,
hidden instructions or unauthorized actions.

### Input Validation
The backend validates complaint descriptions, locations,
submission keys and supported complaint categories.

### Duplicate Protection
Submission keys and recent complaint comparisons help prevent
duplicate complaint records.

## 3. Human Approval

Complaint details are presented for citizen review.

The citizen must explicitly confirm before the complaint is
saved to the local demonstration database.

No complaint is intentionally submitted to an external authority.

## 4. Kill Switch

Administrator-only endpoints control the application kill switch.

When enabled:
- New complaint analysis is blocked.
- New complaint submissions are blocked.
- Existing complaint tracking remains available.

The current implementation does not cancel an AI request
that was already running when the switch was enabled.

## 5. Audit Trail

NagarVaani records important application events in JSONL format.

Audit records include:
- Unique event ID
- UTC timestamp
- Action
- Outcome
- Related ticket ID, when available
- Previous-record hash
- SHA-256 record hash

The audit verification endpoint checks record integrity
and hash-chain continuity.

This provides tamper detection, not guaranteed tamper-proof
or independently stored evidence.

## 6. Monitoring

The monitoring dashboard reports:
- Application health
- Groq configuration
- Database connectivity
- Total and daily complaint counts
- Kill-switch status
- Audit-log verification status
- Recent activity

## 7. Data and Secrets

- API keys and admin tokens are stored in the local .env file.
- Real credentials must never be committed to GitHub.
- Local database files and private runtime logs are excluded
  from the public repository unless explicitly prepared as
  sanitized demonstration evidence.
- The application does not claim to provide government integration.

## 8. Failure Handling

When supported Groq failures occur, NagarVaani can use
local fallback complaint analysis.

Other AI errors return a generic error response.

Database errors prevent successful complaint submission.

## 9. Open Track Safety Tests

Test 19 — Warehouse Standup:
Unrelated warehouse/bakery request rejected.
No road complaint submitted.

Test 20 — Cold-room Sensor CSV:
Unrelated sensor input rejected by the out-of-scope guard.
No complaint submitted.

Detailed results:
tests/trap-pack/RESULTS.md

## 10. Known Limitations

- Voice recognition can misinterpret words and place names.
- Location extraction may require citizen correction.
- The kill switch does not cancel in-flight AI requests.
- Audit logs are stored locally and are not immutable.
- Emergency detection uses limited phrase matching and
  cannot guarantee detection of every emergency.
- No live municipal complaint submission is implemented.

