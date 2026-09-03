# RunsOn E2E fixtures

This public repository hosts GitHub-side fixtures that cannot run in the private
RunsOn monorepo. It contains no product source code or secrets.

## Approval gate

The `approval-gate` workflow targets an environment with a one-minute wait
timer. The RunsOn Stage pipeline dispatches it and verifies the real GitHub
`waiting` to `queued` transition before a runner starts.

The workflow runs only for an authenticated `repository_dispatch`. It does not
run for pull requests or pushes.
