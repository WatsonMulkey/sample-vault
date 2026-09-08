# SampleVault — Ableton Live Project Cataloger

## Status: Paused — pre-PRD, Watson writing PRD and Figma designs

## Project Overview
- **What**: Desktop tool for cataloging Ableton Live projects by key/pitch
- **Tracking**: Linear, FOI team, SampleVault label
- **Repo**: github.com/WatsonMulkey/sample-vault (public)

## Tech Stack
- TBD pending PRD and architecture decisions
- Primary language: Python (likely)
- Ableton .als files are gzipped XML

## Key Files
- `docs/PRD.md` — Product requirements (Watson writes this)
- `docs/ARCHITECTURE.md` — Technical architecture (pending PRD)
- `docs/decisions/` — ADRs for key decisions

## Development Rules
- Watson is writing the PRD and Figma designs himself — don't generate these
- Follow ADR process for architectural decisions (see `docs/decisions/000-template.md`)
- No code implementation until PRD and architecture are approved
- .als files are gzipped XML — never commit sample Ableton projects to the repo

## Deployment
- TBD — desktop app, deployment strategy pending architecture decisions

## Conventions
- Follow the same ADR, scribe, and Linear patterns as other FOIL projects
- Keep CLAUDE.md updated as the project evolves
