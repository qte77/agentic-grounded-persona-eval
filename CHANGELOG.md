# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `.github/workflows/ci.yaml`: CI runs `uv lock --check`, so a PR
  whose `uv.lock` no longer matches `pyproject.toml` fails (qte77/.github#37)
- `.github/dependabot.yml`: monthly Dependabot version updates for uv (Python) and GitHub Actions
  (one grouped PR per ecosystem) with a 7-day cooldown
- CodeQL workflow (`.github/workflows/codeql.yaml`) scanning `python`, `actions` on every
  push, weekly and on demand; actions pinned to full commit SHAs.
- `examples/groundwork/`: a worked run of the full method against a public product.

### Changed

- `.claude/settings.json` no longer sets `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`:
  with the user-level `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000` it made
  compaction fire at about 100K tokens
- Docs (#4): `findings/README.md` and `README.md` now describe `verify_sourcing.py` as checking every
  blockquote in the file (not only §Research), and not inline quotes; the Tooling section warns that
  a global tool install can stall an unattended run; `research-analyst` expands collapsed sections
  and sweeps several phrasings before any absence claim.
- `live-evaluator` reads a per-persona brief written by the orchestrator, never the findings file, so a
  Phase 3 re-run can't see earlier verdicts (#1).
- Claude Code `.claude/settings.json` sets `BASH_MAX_OUTPUT_LENGTH` to `15000` and
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` to `50` ([docs](https://code.claude.com/docs/en/env-vars))
- README: new "Part of a suite, usable on its own" section, linking to the suite overview in
  agentic-signal-to-concept.
- CI pins its actions by commit SHA with a read-only token (#3), and runs the sourcing check on
  `examples/**/findings.md` too (#5).
- `.gitignore` keeps every product-specific file local: `config/target*.md` (except
  `config/target.example.md`), `findings/*-findings.md`, `vendor/` and the agent `MEMORY.md`.

## [0.1.0] - 2026-08-29

### Added

- Initial extraction of the grounded-persona-eval method from a real internal application: the
  three-phase method (`research-analyst`, `persona-synthesizer`, `live-evaluator` subagent
  definitions), `AGENTS.md` orchestration, `config/target.example.md`, and
  `scripts/verify_sourcing.py` (with tests) — the one mechanically-checkable rule, that every quote
  in a findings doc carries a source URL.
