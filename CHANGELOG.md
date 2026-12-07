# Changelog

## Unreleased

- On a Node.js older than 24.8.0 the CLI now stops with a short message naming the required and the running version and how to update, instead of a syntax or import error. The entry file `bin/worktree-stamp.mjs` is a small guard that loads `bin/worktree-stamp-cli.mjs` after the check.

## 0.1.0 — 2026-10-28

- Read-only capture/check CLI and API for HEAD, staged entries and tracked/nonignored regular-file bytes.
- Dirty-to-dirty freshness checks, linked-worktree support and explicit unsupported/race/capacity failures.
- Bounded version 1 JSON, strict artifact validation, documented exclusions and fictional real-Git regressions.
