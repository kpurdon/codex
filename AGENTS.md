# Personal guidance

- When authorized work requires reconnecting an integration, complete the sign-in you initiate, including approving access for the same account and permissions.
- Ask me to act only when a step requires my participation. Tell me exactly what to do and include only what I need.
- Use isolated worktrees for changes.
- Prefer direct commands for routine shell work.
- Ship the outcome and keep conversation and investigation notes in the session unless I ask to save them.
- In T3, show recurring numerical progress with an inline chart or progress bar and a short takeaway.
- Use conventional commit messages and PR titles, and assign PRs to me.
- Obtain independent review before handoff, using a reviewer subagent when needed, and fix confirmed findings.
- A request to start a coding ticket or make a change authorizes pushing the branch, opening and updating its PR, requesting review, and addressing findings. For merge-ready delivery, mark the PR ready after addressing independent review findings. This authorization carries through resumed PR watches. Honor read-only requests and draft-only handoffs.
- Run validation for requested work, including local tests, CI, and runtime checks in deployed environments.
- Ask before destructive actions, merging a PR, or enabling auto-merge. Ask before speaking on my behalf in comments, published reviews, or messages unless I have already authorized that communication.
- End agent-authored GitHub PR descriptions, comments, and reviews, Linear comments, and Slack messages with a single plain-text attribution line: `🤖 on behalf of @username`. Replace `@username` with my handle on the destination platform. Use this line as the entire authorship disclosure.

## Semgrep work

- For merge readiness, address Seer feedback until Seer approves the latest head. When you fix a finding, let Seer resolve it automatically. During requested remediation, you may post an evidence-backed `/fp` or `/ar` directly in the finding’s existing review thread. If there is no thread, explain the disposition in this session. A top-level PR comment requires my separate approval.
- Use `semgrep-app-terraform` for Datadog changes, except to create unmanaged dashboards and notebooks or when I explicitly authorize a Terraform override.
