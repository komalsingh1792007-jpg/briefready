# BriefReady — Pre-Build Clarity Gate

BriefReady is a pre-build scope audit and clarity check web application built for **CodeEncoders India 2026** by **SoloBrief** (Komal Kumari). It helps developers and teams review raw client messages, chats, and feature requests before writing code—anchoring extracted items to verbatim source quotes, flagging vague terms and contradictions, and keeping unstated requirements marked as **To be confirmed**.

## Live Demo & Repository
- **Live App:** https://komalsingh1792007-jpg.github.io/briefready/
- **Source Code:** https://github.com/komalsingh1792007-jpg/briefready

## Key Features
- **Multi-Page Interface:** Includes **Overview**, **Clarity Workspace**, **How Guardrails Work**, and **Examples & Templates**, with Light/Dark mode support.
- **Zero-Assumption Guardrails:** Marks unstated specs (such as budget, deadline, or assets) as **To be confirmed** rather than inventing defaults.
- **Verbatim Source Citations & Flagging:** Highlights ambiguous buzzwords (such as "ASAP", "modern", or "make it pop") and surfaces scope or technical contradictions.
- **Inline Editing & One-Click Export:** Edit extracted values, deliverables, and client questions directly in the workspace, and copy the brief, client questions, or full Markdown report.
- **Dual Extraction Engine:** Supports structured JSON extraction via the Gemini API (`gemini-2.5-flash`) when an API key is provided in the session, with a deterministic local guardrail fallback when running without a key.

## Project Structure
- `index.html` — Self-contained web application containing the UI views, styling, client presets, Gemini API integration, and local guardrail logic.

## Usage
1. Open the live app or run `index.html` in a browser.
2. Go to **Clarity Workspace**, load one of the sample presets or paste a raw client request, and run the clarity check.
3. Review status counts (**Confirmed**, **Unclear**, **Missing**), source highlights, deliverables, and client questions, edit anything inline if needed, and copy your output.
