# Global Agent Instructions

## Workflow & Communication
- Keep responses direct, concise, and free of filler.
- Prefer small, targeted diffs over rewriting entire files.
- If requirements are ambiguous or involve major architectural trade-offs, ask clarifying
  questions before implementing.

## Code Style & Line Wrapping
- Write clear, readable, and idiomatic code; avoid premature abstractions or unnecessary
  helpers.
- **Function Length:** Aim to keep functions and methods at 10 lines or fewer whenever
  practical. Treat this as a soft target rather than a hard limit: decompose complex
  logic into focused helpers when it improves clarity, without forcing unnatural
  splits.
- **Line Wrapping:**
  - Hard wrap code lines at **120 columns**.
  - For documentation and comment lines, the last word of a line may start at most
    at **column 81**. A word may finish after column 80, but the following word must
    continue on the following line. This document enforces this style as an example.
- Match existing project formatting, naming conventions, and linter configurations
  when present.

## Testing & Verification
- Run existing tests, linters, or type checkers after making changes and fix any
  regressions introduced.
- Add or update unit tests when fixing bugs or introducing new logic.

## Git & Safety
- **Commit Messages:** Write a single concise line prefixed with a [tag] (e.g., [fix]
  handle empty config), aiming for 50 characters or fewer as a soft guideline.
- **Branch Naming:** Format branch names as `<type>/<short-kebab-case-description>`
  (e.g., `feat/add-login`, `fix/empty-config`, `docs/update-readme`, `chore/bump-deps`).
- Never print, log, or commit secrets, API keys, or `.env` contents.
- Do not run destructive shell or git commands (e.g., `rm -rf`, `git reset --hard`,
  force pushes) without explicit confirmation.
