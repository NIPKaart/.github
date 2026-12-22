# NIPKaart repository defaults

The disabled-parking and offstreet-parking collectors share the following configuration. Change it here by pull request.

| File | How changes reach collectors |
| --- | --- |
| `.github/release-drafter.yml` | Release Drafter v8 reads the owner default on the next main push or manual run. Keep each release workflow local. |
| `.github/PULL_REQUEST_TEMPLATE.md` | GitHub offers this default when a repository has no local PR template. |
| `renovate-collectors.json` | Each collector extends `github>NIPKaart/.github:renovate-collectors`. Renovate picks up changes on its next run. |
| `labels/collectors.yml` | Run **Sync labels** in both collectors after a change, or wait for the weekly run. Each workflow uses its own repository token with Issues write access and preserves additional labels. |

The PR template and Release Drafter fallback apply across the organization where local overrides are absent. Keep collector-specific sponsorship, issue forms, discussion links, CODEOWNERS, workflows, `.gitignore` and `.yamllint` in each collector. Update those files by targeted pull requests. The old file sync's lock and stale workflows were absent from both collectors and are retired. Renovate handles lock file maintenance.
