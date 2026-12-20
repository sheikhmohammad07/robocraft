<!--
SYNC IMPACT REPORT
==================
Version change: (template, unreleased) → 1.0.0 (initial ratification)

Modified principles: N/A (first ratification; all principles are new)
  - [PRINCIPLE_1_NAME] → I. Spec-Driven AI-Native Delivery
  - [PRINCIPLE_2_NAME] → II. Book-First, Always Deployed
  - [PRINCIPLE_3_NAME] → III. Grounded RAG (NON-NEGOTIABLE)
  - [PRINCIPLE_4_NAME] → IV. Score-Driven Prioritization
  - [PRINCIPLE_5_NAME] → V. Secrets-Only Config & Privacy-Safe Personalization
  - [PRINCIPLE_6_NAME] → VI. Reusable Intelligence (Subagents & Skills)

Added sections:
  - Table of Contents (user request)
  - Technical Constraints & Stack
  - Development Workflow & Quality Gates
  - Changelog (user request)

Removed sections: none (template placeholders all replaced; example comments removed)

Templates requiring updates:
  - .specify/templates/plan-template.md ......... ✅ aligned (Constitution Check gate is
    generic "[Gates determined based on constitution file]"; gates now defined below)
  - .specify/templates/spec-template.md ........ ✅ aligned (mandatory sections unchanged;
    constitution adds no new mandatory spec sections)
  - .specify/templates/tasks-template.md ....... ✅ aligned (phase/user-story structure
    already supports principle-driven tasks: observability, security, docs in Polish phase)
  - .specify/templates/commands/*.md ........... ✅ N/A (directory does not exist in this
    init; no command files reference agent-specific names)
  - README.md .................................. ⚠ PENDING: still default Nx boilerplate;
    no constitution references to fix, but should be replaced with project README
  - docs/quickstart.md .......................... ⚠ PENDING: file does not exist yet;
    create when first feature spec lands

Deferred / TODO items: none — all template placeholders resolved.

Bump rationale: 1.0.0 = MAJOR (initial adoption of governance; no prior version to
preserve compatibility with).
-->

# RoboCraft: Physical AI & Humanoid Robotics Textbook Constitution

**Project**: RoboCraft — AI-native textbook for the Physical AI & Humanoid Robotics
course, plus embedded RAG chatbot (Hackathon I deliverable).

## Table of Contents

- [Core Principles](#core-principles)
  - [I. Spec-Driven AI-Native Delivery](#i-spec-driven-ai-native-delivery)
  - [II. Book-First, Always Deployed](#ii-book-first-always-deployed)
  - [III. Grounded RAG (NON-NEGOTIABLE)](#iii-grounded-rag-non-negotiable)
  - [IV. Score-Driven Prioritization](#iv-score-driven-prioritization)
  - [V. Secrets-Only Config & Privacy-Safe Personalization](#v-secrets-only-config--privacy-safe-personalization)
  - [VI. Reusable Intelligence (Subagents & Skills)](#vi-reusable-intelligence-subagents--skills)
- [Technical Constraints & Stack](#technical-constraints--stack)
- [Development Workflow & Quality Gates](#development-workflow--quality-gates)
- [Governance](#governance)
- [Changelog](#changelog)

## Core Principles

### I. Spec-Driven AI-Native Delivery

Every deliverable — book chapters, Docusaurus infrastructure, RAG chatbot, auth,
personalization, translation — MUST follow the Spec-Kit Plus flow
(`spec → plan → tasks → implement`) before code is written.

- Specs MUST be testable (Given/When/Then acceptance scenarios) and prioritized
  (P1/P2/P3) so each user story is independently deliverable.
- The `Constitution Check` gate in `plan-template.md` MUST pass before Phase 0
  research; violations MUST be justified in the Complexity Tracking table.
- Every user prompt MUST be recorded as a Prompt History Record (PHR) under
  `history/prompts/` per AGENTS.md.

**Rationale**: The hackathon explicitly requires "AI/Spec-Driven Book Creation" using
Claude Code + Spec-Kit Plus; spec-first work is both the grading criterion and the
only reliable way to keep a multi-app repo (book, API, auth) coherent.

### II. Book-First, Always Deployed

The published book is the product. Every change MUST be verifiable on the deployed
Docusaurus site (GitHub Pages).

- The book MUST cover the four course modules in order: (1) ROS 2, (2) Gazebo &
  Unity Digital Twin, (3) NVIDIA Isaac, (4) Vision-Language-Action, including the
  capstone "Autonomous Humanoid" project.
- Every merged change MUST leave `main` deployable; broken builds or 404 chapter
  links are release blockers.
- Chapter content MUST map to the learning outcomes and weekly breakdown in
  `docs/course-details.md`.

**Rationale**: Judges evaluate the published link and the ≤90s demo video; an
undeployed or broken book scores zero regardless of code quality.

### III. Grounded RAG (NON-NEGOTIABLE)

The embedded chatbot MUST answer strictly from book content — no ungrounded answers.

- Answers MUST be grounded in retrieved book chunks (Qdrant) and MUST support
  questions restricted to text the user has selected in the chapter.
- The stack MUST be: OpenAI Agents/ChatKit SDKs (frontend/embedding), FastAPI
  (service), Neon Serverless Postgres (metadata/users), Qdrant Cloud Free Tier
  (vectors).
- Ungrounded or off-book questions MUST be refused or explicitly flagged as
  outside the book, never hallucinated.
- Retrieval quality MUST be testable: a fixed question set with expected source
  chapters exists before any chatbot feature ships.

**Rationale**: The RAG chatbot is 100% of the base score; hallucinated answers
fail both the judges and the product's purpose as a study companion.

### IV. Score-Driven Prioritization

Work MUST be ordered by scoring value: base functionality first, then bonus tracks.

1. **Base (100 pts)**: spec-driven book on Docusaurus + GitHub Pages + grounded RAG
   chatbot — MUST be complete and demoable before any bonus work begins.
2. **Bonus track A (+50)**: reusable intelligence via Claude Code Subagents and
   Agent Skills (see Principle VI).
3. **Bonus track B (+50)**: Better Auth signup/signin with a background
   questionnaire (software/hardware experience).
4. **Bonus track C (+50)**: per-chapter content personalization button for logged-in
   users.
5. **Bonus track D (+50)**: per-chapter Urdu translation button.

Each track MUST be independently demoable and MUST NOT break previously delivered
tracks. A feature not serving a score criterion MUST NOT displace in-scope work.

**Rationale**: The rubric awards up to 50 points per bonus; scope creep outside the
rubric risks the base 100 points and the deadline.

### V. Secrets-Only Config & Privacy-Safe Personalization

- Secrets (OpenAI keys, Neon/Database URLs, Qdrant keys, Better Auth secrets) MUST
  live only in `.env` / environment variables and MUST NEVER be committed or
  hardcoded; `.env.example` MUST document every required variable.
- The signup background questionnaire MUST collect only the fields needed for
  personalization, MUST be disclosed to the user, and MUST NEVER appear in logs,
  error messages, or client-side bundles.
- User background data MUST be used only to personalize content; sharing it with
  third parties requires explicit user consent.

**Rationale**: A leaked key invalidates the submission; the personalization bonus
depends on collecting sensitive background data, which raises the bar for handling.

### VI. Reusable Intelligence (Subagents & Skills)

Bonus automation MUST ship as reusable, repo-committed artifacts — not one-off
prompts buried in chat history.

- Claude Code Subagents MUST live under `.claude/agents/` and Agent Skills under
  `.claude/skills/`, each with a description, inputs/outputs, and at least one
  example invocation.
- Every subagent/skill MUST be independently invocable and MUST NOT encode
  project secrets.
- Reuse MUST be demonstrable in the demo: at least one subagent or skill triggered
  live during book/feature generation.

**Rationale**: The rubric awards bonus points for *reusable* intelligence; an
artifact nobody else can invoke scores nothing and rots immediately.

## Technical Constraints & Stack

Non-negotiable technology decisions for this project:

| Layer | Mandated choice |
|-------|-----------------|
| Book framework | Docusaurus, deployed to GitHub Pages (Vercel accepted) |
| Spec workflow | Spec-Kit Plus (`.specify/`) + Claude Code |
| Chatbot SDKs | OpenAI Agents / ChatKit SDKs |
| API service | FastAPI |
| Database | Neon Serverless Postgres |
| Vector store | Qdrant Cloud Free Tier |
| Auth (bonus) | Better Auth (better-auth.com) |
| Languages | TypeScript/Node (book, frontend, auth), Python (FastAPI, RAG) |

Constraints:

- Monorepo layout agreed in PHR `001`: `apps/book`, `apps/api`, `apps/auth`, plus
  repo-global `.specify/`, `specs/`, `history/`. No turborepo/nx per-app tooling
  beyond the existing Nx workspace scaffolding (YAGNI).
- Agent instructions are single-sourced: root `AGENTS.md` holds all rules;
  root `CLAUDE.md` MUST remain a one-line `@AGENTS.md` import.
- Submission package MUST include: public GitHub repo link, published book link,
  demo video ≤90 seconds, WhatsApp contact number.

## Development Workflow & Quality Gates

1. **Spec gate**: no implementation without an approved `specs/<feature>/spec.md`
   with prioritized, testable user stories.
2. **Plan gate**: `Constitution Check` in `plan-template.md` MUST pass before
   Phase 0; re-checked after Phase 1 design.
3. **Task gate**: `tasks.md` MUST be organized by user story so each story is
   independently implementable, testable, and demoable; tests (when requested)
   MUST fail before implementation (red-green).
4. **PHR gate**: every user prompt MUST produce a PHR under `history/prompts/`
   with verbatim prompt text; failures are warned, never silently skipped.
5. **ADR gate**: architecturally significant decisions (stack swaps, data model,
   auth scheme) MUST be suggested as ADRs and require explicit user consent —
   never auto-created.
6. **Deploy gate**: `main` MUST build and deploy; chatbot MUST answer the fixed
   grounding question set before release.
7. **Review gate**: PRs MUST verify compliance with all six principles;
   unjustified complexity MUST be rejected or logged in Complexity Tracking.

## Governance

- This constitution SUPERSEDES all other practices, READMEs, and agent guidance
  files in case of conflict; nested `apps/*/AGENTS.md` files may add local
  conventions but MUST NOT contradict these principles.
- **Amendment procedure**: propose the change → record the prompt as a PHR →
  update this file → bump `CONSTITUTION_VERSION` per semver → append a Changelog
  entry → propagate impacts to templates (Sync Impact Report above) → get explicit
  user approval before taking effect.
- **Versioning policy**: MAJOR = principle removal/redefinition; MINOR = new
  principle or materially expanded guidance; PATCH = wording/clarification only.
- **Compliance review**: every `/sp.plan` run MUST execute the Constitution Check
  gate; violations require justification in the plan's Complexity Tracking table.
  Every PHR post-creation validation (no unresolved placeholders, correct route,
  complete prompt text) MUST be run and reported.
- Runtime development guidance lives in `AGENTS.md`; this file defines only
  governance and principles.

**Version**: 1.0.0 | **Ratified**: 2026-12-20 | **Last Amended**: 2026-12-20

## Changelog

| Version | Date | Type | Summary |
|---------|------|------|---------|
| 1.0.0 | 2026-12-20 | MAJOR | Initial ratification. Six principles derived from Hackathon I requirements (spec-driven book, deployed Docusaurus, grounded RAG, score-driven scope, secrets/privacy, reusable intelligence). Added Technical Constraints & Stack, Development Workflow & Quality Gates, Table of Contents, and Changelog. |
