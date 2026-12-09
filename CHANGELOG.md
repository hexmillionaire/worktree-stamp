# Changelog

## Unreleased

- Add a Dependabot configuration so the pinned GitHub Actions receive update PRs.

## 0.1.1 — 2026-12-09

- On a Node.js older than 24.8.0 the CLI now stops with a short message naming the required and the running version and how to update, instead of a syntax or import error. The entry file `bin/worktree-stamp.mjs` is a small guard that loads `bin/worktree-stamp-cli.mjs` after the check.
- Security: CLI JSON output escapes bidirectional and invisible format characters in paths (U+061C, U+200B to U+200F, U+202A to U+202E, U+2060 to U+2069, U+FEFF) as `\uXXXX`, the way it already escaped C1 controls. A path such as `safe\u202egnp.exe` displayed as `safeexe.png` in a terminal or review. The artifact stays valid JSON and names the same paths.
- Tests: a regression test plants `core.fsmonitor`, `core.hooksPath`, `core.pager`, `diff.external`, clean/smudge filters, textconv and `core.sshCommand` in the repository's own Git configuration and asserts that capture and check run none of them, with a control showing an ordinary Git command does.
- Tests: fixture repositories disable Git auto-maintenance, whose transient `objects/maintenance.lock` made the read-only `.git` listing comparison flaky on newer Git.
- Releases publish from GitHub Actions on a version tag with npm trusted publishing and a provenance attestation. Add npm `homepage` and `bugs` metadata.

## 0.1.0 — 2026-10-28

- Read-only capture/check CLI and API for HEAD, staged entries and tracked/nonignored regular-file bytes.
- Dirty-to-dirty freshness checks, linked-worktree support and explicit unsupported/race/capacity failures.
- Bounded version 1 JSON, strict artifact validation, documented exclusions and fictional real-Git regressions.
