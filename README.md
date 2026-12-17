# BriefReady — Pre-Build Scope & Clarity Workspace

BriefReady turns messy client requests (chats, emails, rough notes) into structured, verifiable project briefs before development starts. It enforces zero-assumption guardrails by separating **Confirmed** details from **Unclear** phrasing and marking unstated constraints (like budget, deadlines, or assets) as **To be confirmed**, while generating targeted clarification questions for the client.

- **Live App:** https://komalsingh1792007-jpg.github.io/briefready/
- **Repository:** https://github.com/komalsingh1792007-jpg/briefready
- **Team / Author:** SoloBrief (Komal Kumari) — CodeEncoders India 2026 (Round 3)

---

## Features Built

1. **Zero-Assumption Clarity Workspace**
   - Paste raw client requests or load built-in presets (*SaaS Landing Page*, *Campus Errand App MVP*, *Brand Refresh Request*).
   - Categorizes items into **Confirmed**, **Unclear**, and **Missing** (*To be confirmed*) with inline editing, status cycling, and editable client clarification questions.
   - Supports optional session-only Gemini API (`gemini-2.5-flash`) analysis with an automatic deterministic local guardrail fallback when no API key is entered or if a network call fails.
2. **Client-Side Workspace Accounts & Demo Login**
   - Built-in demo credentials for instant testing:
     - **Email:** `demo@briefready.app`
     - **Password:** `BriefDemo2026`
   - Supports one-click demo sign-in, custom workspace switching, and **Guest** mode with isolated per-user `localStorage` state.
3. **Round 2 Improvements Delivered**
   - **Local Browser Persistence (`localStorage`):** Auto-saves project title, raw request text, inline edits, status changes, questions, and theme preference per user workspace across page refreshes.
   - **Downloadable `.md` & Print-to-PDF Export:** Download a formatted Markdown specification (`.md`), copy Markdown to clipboard, or trigger a print-friendly PDF export (`window.print()`).
   - **Side-by-Side Revision Comparison:** Compare an original client request (`v1`) against a follow-up message (`v2`) to spot newly clarified scope and newly introduced phrases.
4. **Editorial Interface & Light / Dark Themes**
   - Responsive single-file interface with Light and Dark modes, starter brief templates, and inline vector illustrations.

---

## Architecture & Implementation Summary

- **Single-File Client Architecture:** Implemented in a self-contained `index.html` using semantic HTML5, CSS custom properties (`data-theme="light" | "dark"`), and vanilla JavaScript—requiring zero build steps or backend servers.
- **Guardrail & Analysis Engine:** Runs deterministic rule checks locally (detecting vague/subjective terms, missing budget/timeline signals, and empty inputs) and optionally queries the Gemini REST API (`gemini-2.5-flash`) with structured JSON output when an API key is provided in the session.
- **State & Storage Layer:** Persists user sessions and workspace snapshots in browser `localStorage` keyed by user identifier, with safe `try/catch` guards so storage restrictions never crash the UI.

---

## How to Run Locally

No dependencies or package installs are required:

```bash
git clone [https://github.com/komalsingh1792007-jpg/briefready.git](https://github.com/komalsingh1792007-jpg/briefready.git)
cd briefready
