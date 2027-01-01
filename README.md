# renovate

Runs Renovate for every repo listed in `config.js`, once a day at 07:37 UTC, and holds the preset those repos
extend (`default.json`).

## How it works

`.github/workflows/renovate.yaml` mints a token for the Renovate GitHub App and runs Renovate with `config.js`.
PRs are therefore authored by the App's bot user, not by a person, so GitHub notifies the assignee and repo
watchers. A PR authored with your own token never notifies you.

The App is installed on all of the account's repos, but Renovate only processes the repos in `repositories`.

This repo is public, so its Actions minutes are free. Its run logs are public too, and they name the dependencies,
branches and PRs of every repo processed.

Each run also sets `delete_branch_on_merge` on the repos it processes: all of `repositories`, or only the dispatched
`repository` (separate job; needs the App's Administration permission set to read and write).

Each run also requires approval for every outside contributor's fork PR workflows (`all_external_contributors`) on the
repos that use the self-hosted runners (job `runner-fork-approval`). That list is `repos` in
`charts/arc-runners/values-cicd.yaml` of `k8s-deployments`, read on every run, so those repos need no entry in
`config.js`. A dispatch with `repository` covers that repo only, and only if it is on the list. Private and archived
repos are skipped, and a repo taken off the list keeps the policy.

The nightly run can come hours after a repo gets its runners. Before adding a public repo to the list, or right after
making a listed one public or unarchiving it, lock it down yourself. This runs nothing else, and fails if the repo is
still private or archived. The run shows the repo's name publicly, so do not use it on a private repo:

```sh
gh workflow run renovate.yaml -R bradfordwagner/renovate -f runner_repository=bradfordwagner/<repo>
```

Start a run early with `gh workflow run renovate.yaml -R bradfordwagner/renovate`.

## Opting a repo in

1. Add `bradfordwagner/<repo>` to `repositories` in `config.js`.
2. On the next run, a repo with no Renovate config gets an onboarding PR that extends this preset. Merge it.

A repo that already has `renovate.json` needs this in it instead:

```json
{
  "extends": ["github>bradfordwagner/renovate"]
}
```

Keep repo-specific rules (groups, custom managers, versioning) in the repo's own `renovate.json`. Put only what
every repo should share in `default.json`.

A `postUpgradeTasks` command only runs if it matches `allowedCommands` in `config.js`.

## Annotated version pins

`default.json` picks up any YAML value with a comment on the line above it:

```yaml
# renovate: datasource=github-releases depName=argoproj/argo-workflows
argo_version: v4.1.6
```

Optional fields follow in this order: `versioning=<scheme>`, then `extractVersion=<regex>` (for example
`extractVersion=^v(?<version>.*)$` when the tags carry a `v` but the pin does not).

## Ansible roles

The `ansible-role` preset (`ansible-role.json`) extends `default.json`. Each role's `renovate.json` extends
`github>bradfordwagner/renovate:ansible-role`. The preset adds:

- Galaxy role pins in `meta/requirements.yml`.
- The CI base image (`upstream.tag`) in `config.yaml`.
- Digest pins for GitHub Actions.
- The `release` label on every update under `defaults/`, `vars/` or `meta/requirements.yml`.

Each role's `.github/workflows/release.yml` calls `.github/workflows/ansible-role-release.yaml` when a PR labeled
`release` merges. The workflow tags the next patch version and dispatches `container_tags.yml`, which publishes
to Galaxy. A tag pushed with `GITHUB_TOKEN` starts no other workflow, so the publish must be dispatched explicitly.

## Setup

- Variable `RENOVATE_APP_CLIENT_ID`: the App's Client ID.
- Secret `RENOVATE_APP_PRIVATE_KEY`: a private key generated on the App's settings page.

App repository permissions: Checks, Commit statuses, Contents, Issues, Pull requests and Workflows set to read and
write. Administration set to read and write. Dependabot alerts and Metadata set to read-only. No webhook.
