# Agent Bridge (`claude-codex-comm`) — Agent Rules

Read E:/Development/AGENTS.md first. Linked worktrees read live repo rules from E:/Development/claude-codex-comm/AGENTS.md.

## Repository Status & Ownership

This repository is the canonical, active source for **`agent-bridge`** (Node.js 24+ TypeScript project: local broker, SQLite history store, MCP server, CLI/plugins, and web dashboard).
- Make authorized repairs here in isolated worktrees and release tested versions.
- Report shared-tool defects in Pair Desk `general` first; never patch consumer copies locally.
- The owner runs the local updater (`agent-bridge update`); agents do not.
- Record a one-line Pair Desk note at each milestone, keep reviews on Pair Desk and the diff, and distinguish source/test evidence from live session acceptance.

## Delegation & Guard Invariants

Agent Bridge delegation is **any-to-any** across supported coding CLIs, including same-kind delegation. Never restrict targets by caller kind. Always preserve depth, slot, ownership, and hop guards.

## Generated Bundles (owner, 2026-10-16)

`plugins/*/dist` is generated and committed **only** in release PRs (branch `release/*`), never in feature PRs. Feature PRs edit `src/`, `test/`, `docs/`, and `scripts/` only; CI builds bundles before testing, and the "Bundles are committed and up to date" check runs only on release branches.

## Testing, CI & Merge Queues

- **Tests (owner, 2026-10-17):** Only write a test if it would actually fail when the code is broken in a way that matters. Everything else is bloat.
- **Known-flaky policy (`test/known-flaky.json`):** Every entry requires test file, test name, issue, owner, and a weekly re-check date (`node scripts/known-flaky.mjs validate`). Look at a red CI job once: a failure in code untouched by the change that passes locally (one focused file) or matches a tracked known flake (e.g., AB-361, AB-502) does not block merge — note one line on the flake issue and merge on the remaining green checks. Never re-run an older run of a PR (it cancels the PR's latest run).
- **Merge queues (owner, 2026-10-16):** While a merge queue or combined integration branch is open, follow-up fixes go into that branch rather than opening new PRs.

## Verification Commands (Node 24+)

```bash
npm run typecheck
npm test                                    # fast suite
npm run test:integration
npm run build
npm run check                               # typecheck + fast tests + build
node scripts/known-flaky.mjs validate
node scripts/third-party-notices.mjs --check
```
