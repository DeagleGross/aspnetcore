---
# Test consumer of the shared pr-docs-check workflow in DeagleGross/arcade-skills.
# The import @ref and helpers-ref must stay pinned to the same arcade-skills commit.
name: "PR Documentation Check"
run-name: "PR Documentation Check #${{ github.event.inputs.pr_number }}"

description: >
  Analyzes a merged pull request dispatched by the pr-docs-check orchestrator or manually,
  classifies conceptual, migration, and breaking-change documentation needs, and either opens a
  draft documentation pull request in DeagleGross/AspNetCore.Docs or records why no documentation
  was created. Implementation lives in DeagleGross/arcade-skills/workflows/pr-docs-check.

max-turns: 50
timeout-minutes: 20

on:
  workflow_dispatch:
    inputs:
      pr_number:
        description: "Pull request number to analyze"
        required: true
        type: string
      existing_draft:
        description: "Skip an existing branch-matched PR before analysis, or refresh a bot draft only if needed"
        required: true
        type: choice
        default: skip
        options:
          - skip
          - refresh
  roles: [admin, maintainer, write]
  # The orchestrator dispatches this worker with GITHUB_TOKEN, so its actor is github-actions[bot].
  bots: [github-actions]
  reaction: none
  status-comment: false

if: ${{ github.repository == 'DeagleGross/aspnetcore' }}

permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: none

concurrency:
  group: "pr-docs-check-${{ inputs.pr_number }}"
  cancel-in-progress: false
  job-discriminator: ${{ github.run_id }}

imports:
  - uses: DeagleGross/arcade-skills/workflows/pr-docs-check/pr-docs-check.md@c952c691bd78caeab0a9aba66cb53e1e023b228b
    with:
      source-repository: deaglegross/aspnetcore
      product-name: ASP.NET Core
      docs-owner: DeagleGross
      docs-repository-name: AspNetCore.Docs
      docs-head-repository-name: AspNetCore.Docs
      docs-content-root: aspnetcore
      docs-branch-prefix: docs/aspnetcore-pr-
      marker-id: aspnetcore-pr-docs-check
      docs-app-client-id-secret: DOCS_BOT_CLIENT_ID
      docs-app-private-key-secret: DOCS_BOT_PRIVATE_KEY
      main-version: "12.0"
      docs-moniker-prefix: aspnetcore-
      migration-directory: aspnetcore/migration/{previous_compact}-to-{version_compact}
      breaking-changes-directory: aspnetcore/breaking-changes/{major}
      release-notes-directory: aspnetcore/release-notes/aspnetcore-{major}
      helpers-repository: DeagleGross/arcade-skills
      helpers-ref: "c952c691bd78caeab0a9aba66cb53e1e023b228b"

engine: copilot
---

## ASP.NET Core guidance

- The table of contents is `aspnetcore/toc.yml`.
- If the change is a What's New feature for the version recorded in `target-version.json`, read `.github/skills/whats-new-include-content-rules/SKILL.md` when that file is available and follow it.
- Release-note entry points are `aspnetcore/release-notes/aspnetcore-<major>.md` with includes under `aspnetcore/release-notes/aspnetcore-<major>/includes/`. Update them only when both already exist.
- Wrap new-version content in `:::moniker range=">= aspnetcore-<version>"` blocks using the recorded `docs_moniker_range`.
