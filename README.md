# Morrow

Morrow is a lightweight celebration-planning command center for weddings, birthdays, and community events. It is intentionally dependency-free so it can be opened locally, reviewed easily, and deployed as a static site.

The current implementation is local-first rather than server-backed: plan changes are saved immediately in `localStorage`, survive refreshes, and hydrate another open Morrow tab through the browser `storage` event without a page reload. A hosted database or multi-user account system is not required for this mode.

## Run

Open `index.html` in a browser. No build step or package install is required.

## Structure

- `index.html` contains the semantic page structure and accessible form controls.
- `styles.css` contains the responsive Midnight Garden visual system and reduced-motion/focus states.
- `app.js` contains the small application state model and user interactions.
- `tests.html` is a zero-dependency browser test runner with 23 assertions, including UI interaction checks.
- `window.MorrowApp` exposes pure planning functions and `runSelfTests()` for browser-based evaluation.

## Quality decisions

- User-provided event names are written with `textContent`, never interpolated into markup.
- Budget values are validated as finite integers from `$100` through `$10,000,000`.
- Local storage is schema-sanitized before it can enter application state.
- The state object is the source of truth; rendering never scrapes visible text back into state.
- Event templates synthesize event-specific tasks, budgets, vendors, ideas, and co-pilot copy.
- `MorrowAI.generatePlan()` is an explainable local GenAI fallback: it produces a complete plan without requiring a network service or API key, while exposing a clear provider seam for a hosted model later.
- Buttons have explicit `type="button"` values to prevent accidental form submission behavior.
- Icon-only controls have accessible labels, and toggle states use `aria-pressed`.
- The modal can be closed with Escape, returns focus to the trigger, and supports backdrop dismissal.
- The app honors `prefers-reduced-motion` and provides visible keyboard focus indicators.
- The UI is responsive without JavaScript-driven layout logic, keeping runtime work small.
- A `storage` listener keeps separate tabs aligned when the same local plan changes.
- Progress tracks expose `role="progressbar"` and update `aria-valuenow` as tasks change.
- Modal keyboard focus is trapped while open and restored to the trigger when closed.
- A skip link lets keyboard and screen-reader users jump directly to the planning workspace.

## Manual smoke test

1. Open `index.html`.
2. Select **New plan**, choose an event type, and submit a valid name and budget.
3. Confirm the breadcrumb, hero copy, and budget summary update.
4. Try an empty name or a zero budget and confirm the plan does not update.
5. Add and complete a task.
6. Save an inspiration card and use **Shuffle ideas**.
7. Open the dialog and close it with Escape.
8. Open `tests.html` and confirm all 23 assertions pass.
9. Open `index.html?selftest=1` and confirm no self-test error is thrown; or run `MorrowApp.runSelfTests()` in DevTools.










| Planned Sprint | Actual Sprint | US ID | User Story Description | MOSCOW | Dependency | Assignee | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S1 | S1 | US-001 | Introduction to project (AI-Powered Project Management and Mentorship System — Aetheris OS) | MUST HAVE | No Dependency | Saiprakash Kulkarni | 3- Completed |
| S1 | S1 | US-002 | Workflow creation, system architecture, and project goal documentation | MUST HAVE | ARCHITECTURE.md | Saiprakash Kulkarni | 3- Completed |
| S1 | S1 | US-003 | Frontend scaffolding and Tactile Frosted Obsidian glassmorphic design system | MUST HAVE | React 18, Vite, Tailwind CSS | Saiprakash Kulkarni | 3- Completed |
| S2 | S2 | US-004 | Document discussion (Agile template, defect tracker, unit testing plan, API design) | MUST HAVE | No Dependency | Saiprakash Kulkarni | 3- Completed |
| S2 | S2 | US-005 | Role-based JWT authentication backend (Student, Faculty/Mentor, Admin), password hashing, token revocation, and Admin OTP | MUST HAVE | Flask, PyJWT, MongoDB | Saiprakash Kulkarni | 3- Completed |
| S2 | S2 | US-006 | Portal-based Login & Registration UI with smart error handling (Create New Account CTA / Invalid email or password) | MUST HAVE | REST API (`/api/v1/auth/*`) | Saiprakash Kulkarni | 3- Completed |
| S3 | S3 | US-007 | Extended 4-section Student onboarding & Edit Profile (Academic Details, Location, Additional Info chips, Documents & Resume Visibility) | MUST HAVE | MongoDB, Flask Auth API | Saiprakash Kulkarni | 3- Completed |
| S3 | S3 | US-008 | Admin Governance Dashboard (institution metrics, Project Registry, faculty provisioning, analytics, audit logs viewer) | SHOULD HAVE | Admin API (`/api/v1/admin/faculty`) | Saiprakash Kulkarni | 3- Completed |
| S4 | S4 | US-009 | Shared Google Gemini client with strict Pydantic schemas, retries, and fallback model handling | MUST HAVE | Google GenAI SDK, Pydantic v2 | Saiprakash Kulkarni | 3- Completed |
| S4 | S4 | US-010 | Multi-agent project planning pipeline (Feasibility, Scope, Tech Stack, Milestones, Risk) with batched AI token tracking | MUST HAVE | Gemini Client, MongoDB | Saiprakash Kulkarni | 3- Completed |
| S4 | S4 | US-011 | AI Project Blueprint UI with sample starter ideas, agent stages, and week-wise milestone persistence | MUST HAVE | `/api/v1/projects/bootstrap` | Saiprakash Kulkarni | 3- Completed |
| S5 | S5 | US-012 | Student execution workspace (Kanban Board, Milestone Timeline, Create Task Modal, Command Palette, AI Copilot Drawer) | MUST HAVE | React Context, Framer Motion | Saiprakash Kulkarni | 3- Completed |
| S5 | S5 | US-013 | Conversational Mentor weekly check-ins with automatic remaining-week replanning (preserving completed weeks) | MUST HAVE | Gemini Mentor & Milestone Agents | Saiprakash Kulkarni | 3- Completed |
| S5 | S5 | US-014 | AI Skill Assessment module (10 MCQs per skill, server-side grading and persistence) | SHOULD HAVE | `/api/v1/skill-assessment/*` | Saiprakash Kulkarni | 3- Completed |
| S5 | S5 | US-015 | Voice input via backend Gemini audio transcription and browser text-to-speech replies | SHOULD HAVE | MediaRecorder, `/api/v1/voice/transcribe` | Saiprakash Kulkarni | 3- Completed |
| S6 | S6 | US-016 | On-demand Documentation Studio (Synopsis, Methodology, Progress Report) with Copy, Markdown (.md), and formatted A4 PDF export | MUST HAVE | Documentation Agent, jsPDF | Saiprakash Kulkarni | 3- Completed |
| S6 | S6 | US-017 | Faculty/Mentor Multi-Team Health Grid with USN, Department/Semester, risk flags, and live per-project AI token usage | MUST HAVE | `/api/v1/dashboard/summary` | Saiprakash Kulkarni | 3- Completed |
| S6 | S6 | US-018 | Faculty Student Detail Modal with 4-section profile, private resume enforcement, and per-project token breakdown | MUST HAVE | `/api/v1/faculty/students/<id>` | Saiprakash Kulkarni | 3- Completed |
| S7 | S7 | US-019 | Backend & frontend performance optimization (batched MongoDB queries, Atlas indexes, auth/CORS caching, optimistic UI, request deduplication) | SHOULD HAVE | PyMongo, Flask-CORS, AppContext | Saiprakash Kulkarni | 3- Completed |
| S7 | S7 | US-020 | Automated unit & integration testing (71 pytest cases with mongomock) and UI bug fixes (portal-blurred modals, responsive empty-state banner) | MUST HAVE | pytest, mongomock, Vite Build | Saiprakash Kulkarni | 3- Completed |
| S8 | S8 | US-021 | Multi-service deployment configuration (`frontend/` + `backend/`), MongoDB Atlas production fix, MIT License, and README/docs update | MUST HAVE | Vercel, GitHub, MongoDB Atlas | Saiprakash Kulkarni | 3- Completed |
| S8 | S8 | US-022 | Backend persistence for RBAC Permission Matrix and inline Document Annotations | SHOULD HAVE | Flask, MongoDB | Saiprakash Kulkarni | 2- In Progress |
| S8 | S8 | US-023 | Drag-and-drop Kanban board enhancement and live WebSocket notifications | COULD HAVE | `@dnd-kit`, WebSockets | Saiprakash Kulkarni | 2- In Progress |
| S8 | S8 | US-024 | GitHub/GitLab commit activity feed integration and light/dark theme toggle | COULD HAVE | GitHub API, Tailwind CSS | Saiprakash Kulkarni | 1- Not Started |
