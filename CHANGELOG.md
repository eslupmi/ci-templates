# Changelog

## v1.6
- `_build-and-push-image.yml`: `delete-untagged` deletes all untagged versions of the package, without the 15-minute age limit

## v1.5
- `_build-and-push-image.yml`: new `delete-untagged` input (default `false`); when `true`, untagged versions of the package older than 15 minutes are deleted after the push

## v1.4
- `_build-and-push-image.yml`: new `dockerfile` input (default `Dockerfile`), the path to the Dockerfile relative to the caller repository root

## v1.3
- `_notify.yml`: `_italic_` text in `CHANGELOG.md` is sent as italic instead of literal `_italic_`; `_` inside words and code stays as is

## v1.2
- `_notify.yml`: `###` section headers in `CHANGELOG.md` are sent as bold text instead of literal `###`
- `_notify.yml`: finds `## <tag>` headers with a suffix, e.g. a release date
- `_notify.yml`: strips blank lines around the release section

## v1.1
- `_migration.yml` runs on the CI runner instead of a server: starts the image under test on fixtures from [eslupmi/tests](https://github.com/eslupmi/tests) `migrations/` (upgrade on startup), runs `--downgrade <release>` and diffs the result with the fixtures
- `_migration.yml`: snapshots are also run through every older release listed in `migrations/versions`: `--downgrade <version>`, upgrade on startup, `--downgrade <release>`, compare with the snapshot
- `_migration.yml`: new `tests-ref` input (default `develop`) and required `ESLUPMI_TESTS_REPO_TOKEN_READ` secret
- `_migration.yml`: `deploy-path` input is deprecated and not used, `HOST`, `PORT`, `USER`, `SSH_KEY` secrets are no longer used

## v1.0
- Initial commit
