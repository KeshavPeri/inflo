# Inflo

A deal operating system for India's creator economy. Inflo gives creators and brands one calm place to run a sponsorship deal from first pitch to final payment, instead of WhatsApp threads, email chains and spreadsheets.

[![Inflo prototype demo](docs/media/inflo-demo.gif)](docs/media/inflo-demo.mp4)

[Watch the demo](docs/media/inflo-demo.mp4) · Open the clickable prototype: download [`docs/mockups/inflo-one.html`](docs/mockups/inflo-one.html) and open it in a browser.

**Status:** pre-launch prototype, not a registered company. "Inflo" is a working name. Built by two co-founders: Devasri (product and design) and Keshav Peri (technology).

## The problem

Brand deals with Indian creators are mostly agreed in chat. Terms get lost, deliverables and usage rights are argued about after posting, and payments are chased by hand. The marketplace is the easy part; the hard part is running the deal.

## What Inflo does

- **Discover:** brands post paid campaigns, product drops and experiences; creators see offers matched to their niche and audience and apply with their media kit attached.
- **Deal room:** every deal has its own chat with a seven-stage tracker, from first contact through contract, content, posting and payment.
- **AI terms summary:** Inflo reads the negotiation and extracts the deal terms (fee, deliverables, posting window, exclusivity, usage rights, revisions, ownership, disclosure). It never guesses: anything not discussed is flagged, and both sides approve before the terms bind.
- **Approvals that match how brands work:** a maker-checker flow where a brand needs two people to sign off, or a single approver where it doesn't.
- **Track:** deals by stage, earnings, money due, and usage rights and exclusivity windows in one view.

## How it works

The production app is an Expo (React Native) client for web and mobile, a Python FastAPI backend and Supabase (Postgres, auth, realtime and row-level security). The browser talks to Supabase directly only for simple reads and writes protected by row-level security; anything that changes a deal's stage, uses AI, creates a document or sends email goes through the backend, which enforces the rules. Every stage change is logged, and sensitive actions write to an audit log.

AI runs behind a single service layer so the model provider can be swapped. Everything runs on free tiers.

## How we built it

Devasri ran the product and design side: the brand, the design system and token set, a custom icon library and the high-fidelity HTML prototypes in `docs/mockups/`.

Keshav owns the technology. He wrote ten design documents before any code (stack, scope, a 42-table data model, the deal state machine, roles and permissions, API split, AI parser, notifications and security) and a phased workplan, then built the app with Claude Code working from that spec. Each feature is traced from requirement to code to test in `docs/rtm.md`; 76 features are marked built so far.

## Tech

Expo, React Native Web, TypeScript, gluestack-ui, NativeWind, Zustand · Python, FastAPI, WeasyPrint · Supabase (Postgres, Auth, Realtime, RLS) · Gemini behind an AI service layer · Resend.

---

## For developers

Start with `CLAUDE.md` and `docs/technical-spec.md`, the consolidated build spec. Running locally is covered in `docs/LOCAL-APP-TESTING.md`; session-by-session progress is in `docs/progress.md`.

| Folder | What's in it |
|---|---|
| `frontend/` | Expo app (TypeScript) |
| `backend/` | FastAPI app, SQL migrations, tests |
| `docs/` | Specs, design direction, design tokens, mockups, progress log |
