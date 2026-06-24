# AI Adoption Tracker — Requirements Specification
**Version:** 0.1  
**Programme:** 6-Month AI Adoption Programme — Software Engineering Department  
**Author:** Programme Champion  
**Status:** Approved for development

---

## 1. Background

The AI adoption programme runs over 6 months across a software engineering team of 25 engineers. Engineers use Claude, Gemini, and ChatGPT on non-sensitive and hobby projects running in Gitpod. The programme is structured in three phases, each targeting four key results (KRs):

- **KR1 — Requirements:** AI as primary mechanism for writing specs and user stories
- **KR2 — Design Critique:** AI design critic embedded in every review (Phase 2 onwards)
- **KR3 — Coding:** AI as the default for search, explanation, and code generation
- **KR4 — Automation:** AI agents for docs, testing, regression, and QA (Phase 2 onwards)

The champion needs visibility into whether engineers are building AI habits between phase checkpoints, and a way to present adoption progress to management — without adding significant overhead to engineers.

---

## 2. Users

| User | Description |
|------|-------------|
| **Engineer** | One of 25 team members. Fills in a bi-weekly check-in. Wants it fast and frictionless. |
| **Champion** | Programme lead. Monitors adoption trends, milestone completion, and manages submissions. |
| **Management** | Views aggregated progress for reporting purposes. Read-only. |

---

## 3. Constraints

- Runs entirely in Gitpod — no external services
- Data persists across Gitpod sessions (SQLite or file-based storage)
- No authentication in v0.1 — name selection from a dropdown is sufficient
- Accessible via browser on a Gitpod-exposed port
- No Docker, no external APIs, no build pipeline required
- Must start with a single command; dependencies installable via one script

---

## 4. Functional Requirements

### FR1 — Check-in Form

- Accessible at `/checkin`; linked via a prominent button on the dashboard
- Engineer selects their name from a dropdown of 25 names (no login required)
- Form adapts to the current programme phase:
  - **Phase 1 (Months 1–2):** KR1 and KR3 questions only
  - **Phase 2 (Months 3–4):** All four KRs
  - **Phase 3 (Months 5–6):** All four KRs
- **Habit pulse** — one frequency question per active KR, using a 4-point scale:
  - `Rarely` / `Sometimes` / `Most of the time` / `Always`
  - KR1: *"How often did you use AI to write or refine requirements this fortnight?"*
  - KR2: *"Did you run an AI critique before any design reviews this fortnight?"*
  - KR3: *"How often did you use AI as your first stop for coding questions this fortnight?"*
  - KR4: *"Did AI generate any tests or documentation for you this fortnight?"*
- **Milestone flag:**
  - *"Did you complete a milestone this fortnight?"* → Yes / No
  - If Yes: freetext or link field appears — *"Describe it briefly or drop a link"*
- **Open field:**
  - *"Anything to note — a win, a frustration, a tool that surprised you?"*
  - Optional freetext
- Each submission is timestamped on save
- Duplicate guard: if an engineer submits more than once in the same fortnight, show a warning before allowing a second submission (soft block — warn, do not hard reject)

---

### FR2 — Dashboard

- Default landing page at `/`
- No login required to view
- **Phase indicator:** clearly displays the current phase and active KRs at the top
- **Team adoption trend:** line or bar chart showing average habit pulse scores over time, per KR — updated with each new check-in cycle
- **Per-engineer table:** one row per engineer showing:
  - Name
  - Last check-in date
  - Submission streak (consecutive fortnights with a submission)
  - Latest habit pulse scores per active KR
- **Milestone log:** chronological list of milestone completions, showing engineer name, submission date, and description/link
- **Check-in button:** prominent link to `/checkin`

---

### FR3 — Champion Controls

- Accessible at `/admin` (no password in v0.1; password protection deferred to v0.2)
- **Phase control:** champion can set the current phase (1, 2, or 3); this controls which KR questions appear in the check-in form
- **Submission management:** champion can edit or delete any individual submission
- **CSV export:** champion can download all submission data as a CSV for management reporting

---

## 5. Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR1 | Dashboard and form load in under 3 seconds on a standard Gitpod workspace |
| NFR2 | Application starts with a single command (e.g. `python app.py` or `npm start`) |
| NFR3 | All dependencies installable via one script (`pip install -r requirements.txt` or equivalent) |
| NFR4 | Data persists across Gitpod workspace restarts using file-based storage (SQLite preferred) |
| NFR5 | No external network calls required at runtime |

---

## 6. Out of Scope (v0.1)

- Authentication or role-based access control
- Password protection on `/admin`
- Slack or email notifications / reminders
- Integration with Gitpod activity logs or pull request data
- Mobile optimisation
- Multi-team or multi-programme support

---

## 7. Recommended Stack

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Backend | Python + Flask | Lightweight, single file to start, SQLite in stdlib, easy Gitpod port exposure |
| Database | SQLite | Zero config, file-based, persists across restarts, no separate process |
| Frontend | Plain HTML + CSS + JavaScript | No build step, loads instantly, easy to extend |
| Charts | Chart.js (CDN) | No install required, good defaults, works with plain JS |

---

## 8. Open Questions (Resolved)

| # | Question | Resolution |
|---|----------|------------|
| OQ1 | How many engineers? | 25 — dropdown of 25 names; dashboard uses table layout |
| OQ2 | Can the champion edit/delete submissions? | Yes — via `/admin` route, no password in v0.1 |
| OQ3 | Default landing page — dashboard or form? | Dashboard at `/`; form at `/checkin` via prominent button |

---

## 9. Suggested Prompt for AI Coding Tools

When using this spec as a brief in Claude, Gemini, or ChatGPT:

> *"Act as a senior software engineer. I have a requirements spec for a small web app. Before writing any code, ask me any clarifying questions you have. Then propose a file structure and tech stack, and wait for my approval before generating any code."*

Then paste this document in full.
