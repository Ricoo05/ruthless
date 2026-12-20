# RUTHLESS project status

## What it is

Version 0.30.0 is an intelligence research workbench for preserving public-source reports, reviewing official India advisory changes, and tracing analyst decisions.

## Stack and layout

Node.js 24, built-in SQLite, and dependency-free browser JavaScript. The maintained UI and analysis tools live in `dist/`. Local services are in `collection/`, `backend/`, and `scripts/`.

## How to run and test

- Start with Node 24.22.1 using `node scripts/serve-research.mjs`. Open `http://127.0.0.1:4181/#collection` and select **Inspect retained public capture**.
- Verify with `node scripts/verify.mjs check`, `node scripts/verify.mjs test`, and `node scripts/scan-secrets.mjs`.

## Done

- Official advisory capture with original-response retention, topic comparison, historical replay, and analyst review.
- Document intake, assessments, verification tasks, corrections, review history, and a documented public portfolio demo.
- Verified on GitHub main at `29c4f84a6d7dbd1f528b6b098c82ff391da5ab8c`.
- All four GitHub Actions jobs and 415 local tests passed.
- The publication update pins patched `tar` and `semver` versions in the optional semantic runtime.

## In progress

- No active implementation work.

## Next

- Show the recruiter the public repository and the retained India advisory walkthrough.

## Known limits

The local journal is single-user. The Sites demo requires owner sign-in. Public source adapters depend on upstream availability. Attack prediction, prevention effectiveness, and agency readiness remain unvalidated.
