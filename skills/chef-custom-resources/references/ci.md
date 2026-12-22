# Cookbook PR checks

One coordinator watches the batch. Use the trusted
[meta checkout](https://github.com/sous-chefs/meta) when it includes
`workflows/workflow-cookbook-ci.yaml`. From its root, pass the full SHA
that was reviewed for each PR. Replace both examples before running.

```sh
swamp workflow run cookbook-ci --json \
  --input 'prs:json=["nfs#185@bbcceef3bc13229da545f0120b13cbb9fee45212","etcd#218@d3ff7ab56704342d44d18c28b2d4fb50db97f6ab"]'
```

Check workflow success first. Read each step's `outputs.stdout` as JSON.
Swamp success means the report ran. Only `passed` means GitHub reported
passing checks and a successful PR run of `ci.yml` at the reviewed head.
It grants no approval.

- For `pending`, resume
  only outstanding PRs after the five-minute window. Avoid duplicate
  watchers and repeated organisation-wide status queries.
- For `head-changed`, inspect the new diff and renew review.
- For `failed`, isolate the first failing job with `gh pr checks`.
  While a run is active, use the skill's `bin/gh-ci-job-logs` with the run
  URL. If logs are unavailable, use `gh run view --job ID --log` after
  completion. Retry only confirmed transient failures once the run finishes.
  Reproduce code failures on the affected platform.
- Leave excluded, closed and merged PRs alone. Treat missing reports,
  API errors and ambiguous results as unverified.

Without Swamp, run `ruby scripts/pr-check.rb 'cookbook#number@sha'`
from meta. Without the helper, use `gh pr checks` and
`gh event listen` for check-suite completion or head changes. Recheck
after events and timeouts because a suite can finish before the whole
matrix or while the listener is disconnected.

Before an authorised merge, check the live head, base, required checks,
full CI workflow, unresolved threads and review decision. Match the
reviewed SHA at merge time. Never infer release approval from green CI.
