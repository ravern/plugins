# Greptile Codex Plugin

Use Greptile from Codex to inspect PRs, address review feedback, and improve repo-specific coding standards.

## Included skills

- `check-pr`: inspect a GitHub PR, GitLab MR, or Perforce CL for unresolved comments, failing checks, incomplete descriptions, and actionable review feedback.
- `cli-review`: run a Greptile CLI review from the current local checkout and summarize findings.
- `greploop`: iterate until Greptile reaches 5/5 confidence with zero unresolved comments.

## MCP

This plugin bundles Greptile MCP configuration for reading Greptile product data such as PR comments, review state, feedback search, custom context, and review analytics. Set `GREPTILE_API_KEY` to authenticate.

## Build provenance

- Skills source: https://github.com/greptileai/skills.git
- Branch: main
- Commit: 7a34572951f296d7f2a05e69e8494136cb00c85e

