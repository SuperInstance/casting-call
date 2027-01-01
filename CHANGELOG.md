# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `docs/M3_1_FLASH_CAPABILITIES.md` Appendix B — **qwen3-coder-next measured on a real task**
  (the fleet's own open-PR census), against an independent census taken 11 minutes earlier:
  58 of 60 rows exactly right and **zero fabrications**, but 24 open PRs missed (500 of 5,754
  repos scanned, unstated), the CI verdicts written into the wrong column so the `CI` column
  reads empty, a false "0 repos with no workflows" (the real count is 10), and empty stdout.
  The routing rule it earns: **give a local model the set, not the search — and parse its output
  rather than reading it.**
- `docs/M3_1_FLASH_CAPABILITIES.md` — a cited audit of `MINIMAX_M3_1_FLASH` against the fleet's
  own history: measured strengths, measured limitations (notably fleet-local confabulation at ~50%),
  the harness-level hazards any model on this stack hits, and the three-tier routing pattern
  (M4 for judgment, M3.1-Flash for mechanical execution, local models for bounded work).
  Every claim carries a `path:line` locator.

### Changed
- README — added a "Fleet addition — 2027-01-01" section pointing at the capabilities document and
  stating the routing rule it earns: *route by decision-maturity, not by task size*.

## [0.2.0] - 2026-08-05

### Fixed
- Syntax error in atlas.py: unterminated string literal in DEEPSEEK_V3 failure_modes (mixed quotes)
- Test count: updated test_default_has_all_models from 13 to 15 models (GRANITE_3_1_2B and QWEN_0_5B added)

### Added
- MIT LICENSE
- This CHANGELOG.md

## [0.1.0] - 2026-08-04

### Added
- ModelAtlas with 15 model profiles covering the full SuperInstance fleet
- CastingDirector for role-to-model routing with counterpoint enforcement
- Tempo profiles for pipeline roles
- What-if analysis for model swaps
- Harness notes for integration patterns
- 86-test comprehensive suite covering atlas, casting, counterpoint, and what-if
