# Changelog

## v1.1
- `_migration.yml` runs on the CI runner instead of a server: starts the image under test on fixtures from [eslupmi/tests](https://github.com/eslupmi/tests) `migrations/` (upgrade on startup), runs `--downgrade <release>` and diffs the result with the fixtures
- `_migration.yml`: snapshots are also run through every older release listed in `migrations/versions`: `--downgrade <version>`, upgrade on startup, `--downgrade <release>`, compare with the snapshot
- `_migration.yml`: new `tests-ref` input (default `develop`) and required `ESLUPMI_TESTS_REPO_TOKEN_READ` secret
- `_migration.yml`: `deploy-path` input is deprecated and not used, `HOST`, `PORT`, `USER`, `SSH_KEY` secrets are no longer used

## v1.0
- Initial commit
