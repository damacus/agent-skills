---
name: chef-custom-resources
description: >-
  Triage, fix, build or migrate Chef Infra cookbooks for Sous Chefs. Use for
  custom resources, ChefSpec, Kitchen, InSpec, cookbook docs and CI failures.
---

# Chef custom resources

Read the cookbook's `AGENTS.md`, recent decisions, current implementation
and relevant tests. Respect retirement decisions and compatibility promises.

## Choose the scope

- **Triage** is read-only. Check open issues and PRs against current main.
  Distinguish reported bugs from proposed features. Give each candidate
  a source location and a way to verify it. Stop before editing.
- **Maintenance** is the default for fixes and incremental features. Keep
  the existing public API, platform coverage and workflow pins unless the
  requested change requires otherwise. Skip migration work.
- **New cookbook or full migration** follows the
  [migration guide](references/migration.md). Use its assessment section
  for migration triage. Confirm scope before removing public recipes,
  attributes or platforms if the request leaves that decision open.

## Implement and verify

1. Reproduce the issue or write a failing example. Trace the public wrapper
   through partials, helpers, templates and notifications. Test explicit
   values, omitted defaults and removal where applicable. See
   [resource patterns](references/custom-resource-patterns.md) and
   [ChefSpec](references/chefspec-patterns.md).
2. Make a focused change. Update the [resource docs](references/documentation-patterns.md)
   when behaviour changes. For systemd changes see
   [service patterns](references/systemd-patterns.md).
3. Check the repo's CI and hooks. From the cookbook root, when a sibling
   `sous-chefs/meta` checkout has the helper, run
   `ruby ../meta/scripts/verify-cookbook.rb origin/main`. Otherwise run
   `git diff --check origin/main...HEAD`, `git diff --cached --check` and
   `git diff --check`. Lint changed Markdown and YAML using repo settings,
   and run `cookstyle` and `chef exec rspec` for runtime changes. Include
   new files and branch commits. API commits skip local Git hooks.
4. For runtime changes, resolve changed Policyfiles or test cookbooks with
   `chef install Policyfile.rb` where applicable. Use `kitchen list` with the
   CI driver and select suites that exercise each changed behaviour. Cover
   both sides of version gates, affected package families and actual service
   reloads. Use a VM when Docker skips the path under test. Verify a second
   converge updates zero resources and the expected
   [InSpec controls](references/inspec-patterns.md) run and pass.
5. Save long runs to named logs. Report suite, platform, result and the
   first actionable error. For docs-only edits, lint and check examples.
   State any untested path. Rerun affected checks after review fixes.

## Publish and follow up

Use the installed PR skill (`pr` or `github-pr`) when publishing. Drafting
can start earlier. Publish only after verification and any required review.
Use a focused Conventional Commit title that explains the user-visible
change. Keep CI-only maintenance out of cookbook release notes.

For multiple PRs, assign one coordinator. Each implementer hands back the
PR URL, exact reviewed head SHA, test evidence and remaining risks.
Use the [CI workflow](references/ci.md) for waits and failure diagnosis.
Verify the reviewed revision, independent clearance, green checks and
merge permissions immediately before each authorised merge.

Keep release PRs separate. When asked to hold releases, verify that they
remain open, auto-merge is off and published versions are unchanged.
Count distinct improvements even when the notes group them under one title.
Report omissions separately.
