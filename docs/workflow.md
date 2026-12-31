# Workflow

How a change goes from an issue to `main`.

## Issues

- Every change starts with a GitHub issue. No work without an issue.
- Write every issue with the sections of the Task or Bug form in `.github/ISSUE_TEMPLATE/` and set its issue type.
- Every Task belongs to a milestone.

## Pull requests

- Work on a short branch and open a PR into `main`. Never commit directly to `main` and never force-push it.
- Keep PRs small. Every feature comes with tests. Fill in the PR template.
- The PR title becomes the squash commit message, so make it precise.
- List each closed issue on its own "Closes #N" line in the "Related issues" section of the PR.
- Squash merge. From milestone 1, only with green CI (required status checks).

## Definition of done (per issue)

- `dotnet build` and `dotnet test` pass
- Acceptance criteria of the issue are met
- Docs are updated when behavior or a decision changed (README, `docs/architecture.md`, an ADR in `docs/adr/` for significant decisions)
