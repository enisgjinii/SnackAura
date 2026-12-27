# Contributing to SnackAura

Thanks for your interest in contributing to **SnackAura**!

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Bug reports** — open an issue using the bug report template with clear reproduction steps.
- **Feature requests** — open an issue using the feature request template and describe the problem first.
- **Pull requests** — keep changes focused and explain what changed and why.
- **Security issues** — **do not** open a public issue; follow [SECURITY.md](SECURITY.md).

## Workflow

1. Branch from the default branch: `feat/<topic>`, `fix/<topic>`, `docs/<topic>` or `chore/<topic>`.
2. Install dependencies and use the scripts defined in the project manifest.
3. Never commit environment files, credentials, tokens, customer data or generated build output that is ignored by Git.
4. Run the checks relevant to the change (lint, typecheck, tests, build) and note them in the pull request.
5. Open a pull request with a clear summary, test notes and screenshots for visible UI changes.

## Commit style

Use short, imperative commit subjects, for example:

- `feat: add ...`
- `fix: correct ...`
- `docs: update ...`
- `chore: ...`

## Review

The maintainer reviews pull requests on a best-effort basis. Changes that touch pricing, checkout, authentication, personal data or production configuration require extra verification.
