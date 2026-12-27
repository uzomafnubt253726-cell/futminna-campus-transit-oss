# Contributing to `futminna-campus-transit-oss`

Thank you for your interest in contributing to **futminna-campus-transit-oss**, an open-source campus shuttle tracking API and mobile client designed for Nigerian university environments.

## Branch Naming Conventions
Create branches from `main` using lowercase, hyphen-separated names:
- `feat/<short-description>` — new features (e.g., `feat/shuttle-eta-websocket`)
- `fix/<short-description>` — bug fixes (e.g., `fix/gps-drift-filter`)
- `docs/<short-description>` — documentation updates (e.g., `docs/api-auth-flow`)
- `chore/<short-description>` — tooling, CI, or dependency updates
- `refactor/<short-description>` — code changes without behavior changes

## Commit Messages (Conventional Commits)
Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

`<type>(<optional-scope>): <concise summary in imperative mood>`

- **Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`
- **Examples:**
  - `feat(api): add campus stop geofence endpoint`
  - `fix(mobile): handle offline cached shuttle routes`
  - `docs(governance): update PR review checklist`

## Pull Request (PR) Criteria
Before opening a PR, verify all of the following:
1. **Scope & Atomic Diff:** Keep PRs focused on one issue; reference it in the body (e.g., `Closes #12`).
2. **Tests & Checks:** Unit/integration tests pass locally and CI checks are green.
3. **Code Quality:** Linting and formatting match project rules; no hardcoded secrets, API keys, or university credentials.
4. **Documentation:** Update `README.md` or API docs if endpoints, environment variables, or setup steps change.
5. **Review Approval:** At least one maintainer approval is required, and all review threads must be resolved before merge.
