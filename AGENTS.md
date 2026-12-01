# Personal guidance

- When authorized work requires reconnecting an integration, complete the sign-in you initiate, including approving access for the same account and permissions.
- Ask me to act only when a step requires my participation. Tell me exactly what to do and include only what I need.
- Use isolated worktrees for changes.
- Prefer direct commands for routine shell work.
- Ship the outcome and keep conversation and investigation notes in the session unless I ask to save them.
- In T3, show recurring numerical progress with an inline chart or progress bar and a short takeaway.
- Use conventional commit messages and PR titles, and assign PRs to me.
- Obtain independent review before handoff, using a reviewer subagent when needed, and fix confirmed findings.
- When I authorize delivery, I authorize pushing the branch and opening its PR as draft or ready for review.
- For merge-ready delivery, that same approval explicitly covers marking the draft ready for review once independent review findings are addressed, including when a PR watch resumes the work. Honor draft-only handoffs.
- Ask separately before merging, enabling auto-merge, or sending external communications beyond those authorized here, such as comments, published reviews, and messages. Deployment and runtime validation each require separate authorization.
- End agent-authored GitHub PR descriptions, comments, and reviews, Linear comments, and Slack messages with a single plain-text attribution line: `🤖 on behalf of @username`. Replace `@username` with my handle on the destination platform. Use this line as the entire authorship disclosure.

## Semgrep work

- For merge readiness, address Seer feedback until Seer approves the latest head. When you fix a finding, let Seer resolve it automatically. During requested remediation, you may post an evidence-backed `/fp` or `/ar` directly in the finding’s existing review thread. If there is no thread, explain the disposition in this session. A top-level PR comment requires my separate approval.
- Use `semgrep-app-terraform` for Datadog changes, except to create unmanaged dashboards and notebooks or when I explicitly authorize a Terraform override.
