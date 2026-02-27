# ADR-001: Project Inception — SampleVault

## Status

Accepted

## Context

Watson wants a desktop tool for cataloging Ableton Live project files by key/pitch, with future lyrics annotation and rhyme analysis. Key decisions needed:

1. What to name the project
2. Whether to use a separate repo or add to the Dev monorepo
3. How to track work in Linear alongside existing FOIL projects

## Options Considered

### Naming
1. **SampleVault** — Evokes a curated collection; "vault" implies safe storage and organization
2. **AbletonCatalog** — Descriptive but generic, ties too tightly to one DAW
3. **PitchIndex** — Focuses on key/pitch but misses the broader vision (lyrics, rhymes)

### Repository
1. **Separate repo** — Own git history, own CI/CD, clean boundaries
2. **Subfolder in Dev monorepo** — Easier to manage but clutters the monorepo

### Linear Tracking
1. **FOI label** — Use SampleVault label within existing FOI team workspace
2. **Separate team** — Overkill for a solo project in early stages

## Decision

- **Name**: SampleVault — broad enough for the full vision (catalog + lyrics + rhyme analysis), memorable, and available on GitHub
- **Separate repo**: `WatsonMulkey/sample-vault` — follows the same pattern as foil-industries-v2 and other standalone projects. The parent Dev `.gitignore` excludes it
- **FOI label**: SampleVault label in the FOI team — keeps all FOIL work in one place without overhead of a separate workspace

## Consequences

- SampleVault has its own git history and can be deployed independently
- Parent Dev repo `.gitignore` must include `sample-vault/` (same pattern as `foil-industries-v2/`)
- Linear tickets use `SampleVault` label — easy to filter but shares the FOI board
- Future: if the project grows significantly, can migrate to its own Linear team
