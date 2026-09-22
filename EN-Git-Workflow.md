# Git Workflow

Binding Git workflow for the Real-Estate-Maintenance-Optimizer repository.

- Remote `origin`: https://github.com/davidebschke/Real-Estate-Maintenance-Optimizer
- Main branch: `main`
- CODEOWNER: `@davidebschke` (see `.github/CODEOWNERS.md`)
- New features/fixes via feature branches and pull requests against `main`.

## Issue Effort Labels and Model Selection

- Every GitHub issue created in this repository — manually, via an `.github/ISSUE_TEMPLATE/` template, or automatically via the `speckit-taskstoissues` skill — must get exactly one of the repository's existing effort labels attached at creation time (not as a later follow-up edit): `Low-Effort`, `Medium-Effort`, or `High-Effort`.
- Effort guideline for the estimate:
  - **Low-Effort**: change confined to a single file or a small, self-contained unit (e.g. a copy/typo fix, a config tweak, a single new endpoint or component with no new architecture).
  - **Medium-Effort**: one feature slice end-to-end across a handful of files (e.g. a new frontend component plus its store/composable/tests, or a backend endpoint plus service/repository/tests), without a cross-cutting architectural change.
  - **High-Effort**: cross-cutting or architecture-level change, anything touching Spring Security/JWT, or work spanning both frontend and backend plus their readmes/Wiki pages.
- Whoever implements the issue must match the model's reasoning effort to its label: `Low-Effort` → Sonnet 5 at low reasoning effort, `Medium-Effort` → Sonnet 5 at medium reasoning effort, `High-Effort` → Sonnet 5 at high reasoning effort.
- When Claude Code creates the issue itself, it must perform this effort assessment before calling the issue-creation tool, so the label is set in the same call that creates the issue.

## Post-Implementation Code Review

- After finishing any non-trivial implementation task, Claude Code must first commit the result as-is, following the repository's commit-message conventions.
- Only after that commit exists, Claude Code must run a critical code review against it at a fixed high reasoning effort level (Sonnet 5, high reasoning effort) — independent of the issue's own effort label above — and the review must be extremely critical, surfacing every plausible correctness, security, and robustness issue rather than only the obvious ones.
- Confirmed findings must be fixed and committed separately, as a follow-up commit on top of the original implementation commit, so the implementation and the review-driven fixes stay distinguishable in history.
