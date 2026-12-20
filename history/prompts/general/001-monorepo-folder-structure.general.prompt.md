---
id: 001
title: Monorepo folder structure proposal
stage: general
date: 2026-12-20
surface: agent
model: mimo-v2.6-flash-free
feature: none
branch: none
user: unknown
command: /sp.phr
labels: [monorepo, folder-structure, agent-context, spec-kit-plus]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
 - history/prompts/general/001-monorepo-folder-structure.general.prompt.md
tests:
 - none
---

## Prompt

i want to build this hackathon @docs/Hackathon I_ Physical AI & Humanoid Robotics Textbook.md so what folder structure should i follow i was thinking for monorepo architecture but AGENTS.md and CLAUDE.md will conflict and otehr things

Attached file: docs/Hackathon I_ Physical AI & Humanoid Robotics Textbook.md
(full attachment content is preserved byte-identical at that repo path; referenced by path to avoid transcription drift)

## Response snapshot

Recommended a single-repo (monorepo) layout: `apps/book` (Docusaurus → GitHub Pages), `apps/api` (FastAPI RAG + personalization/translation), `apps/auth` (Better Auth Node service), plus repo-global Spec-Kit Plus artifacts (`.specify/`, `specs/`, `history/`), bonus evidence in `.claude/{agents,skills}`, and CI in `.github/workflows`. The AGENTS.md/CLAUDE.md conflict is eliminated by single-sourcing: root `AGENTS.md` holds all rules, root `CLAUDE.md` contains only `@AGENTS.md` (Claude Code import), and per-app rules live in nested `apps/*/AGENTS.md` files that only add local conventions. No turborepo/nx — each app keeps its own lockfile (mixed Node/Python ecosystems, YAGNI).

## Outcome

- ✅ Impact: Repo architecture decided; agent-instruction duplication conflict resolved via single-source + import-pointer pattern
- 🧪 Tests: none
- 📁 Files: 1 PHR created
- 🔁 Next prompts: Scaffold the tree; `/sp.constitution`; `/sp.specify` for first feature; confirm bonus scope and backend host
- 🧠 Reflection: Dual agent-instruction files drift only when content is duplicated; a one-line `@AGENTS.md` pointer keeps both tools in sync without touching Spec-Kit's update-agent-context script (which only appends to `## Active Technologies` / `## Recent Changes` sections)

## Evaluation notes (flywheel)

- Failure modes observed: `.specify/scripts/bash/create-phr.sh` does not ship with this init (only PowerShell scripts present); used agent-native fallback per AGENTS.md step 3. Attachment text referenced by path instead of duplicated to guarantee byte fidelity.
- Graders run and results (PASS/FAIL): none
- Prompt variant (if applicable): n/a
- Next experiment (smallest change to try): Scaffold the recommended tree and validate that Claude Code resolves the root `CLAUDE.md` → `AGENTS.md` import in a smoke test
