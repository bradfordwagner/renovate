---
name: renovate
description: Triage the open Renovate PRs across every bradfordwagner repo — list them, read release notes, run each repo's own checks, recommend merge/hold/close, and act only on approval. Use for /renovate, "check my renovate PRs", "what dependency updates are waiting", or approving updates held on a Dependency Dashboard.
---

# Renovate PR triage

Renovate runs from `bradfordwagner/renovate` as the `bradfordwagner-renovate` GitHub App, once a day at 07:37 UTC,
for the repos in `config.js`. Every PR and Dependency Dashboard it creates is authored by the App and assigned to
`bradfordwagner`.

## 1. List

```sh
gh search prs --author app/bradfordwagner-renovate --owner bradfordwagner --state open \
  --json repository,number,title,labels,url
```

Search is indexed and can lag minutes behind a fresh run. If it comes back empty right after a run, ask each repo in
the allowlist directly:

```sh
gh api repos/bradfordwagner/renovate/contents/config.js -q .content | base64 -d \
  | grep -oE '"bradfordwagner/[^"]+"' | tr -d '"' \
  | while read -r r; do gh pr list -R "$r" --author app/bradfordwagner-renovate --json number,title,url; done
```

Also read each repo's open Dependency Dashboard issue. Updates held behind `dependencyDashboardApproval` (for example,
k3s minors in `infra`) appear only there, never as PRs. For issues, `--author` takes the bot login, not the `app/`
form, which matches nothing:

```sh
gh issue list -R "$r" --author 'bradfordwagner-renovate[bot]' --state open --json number,title
```

## 2. Triage each PR

- `gh pr view <n> -R <repo> --json body,files,labels,statusCheckRollup,mergeable`. The body carries the version
  range, the release notes, and any `prBodyNotes` the repo's `renovate.json` attaches. Those notes name coupled
  changes Renovate cannot make itself, such as a pin mirrored in another repo. Treat them as part of the change.
- Read the release notes for the whole range, not only the last version. Call out breaking changes, removed
  options, CRD changes and minimum-version bumps.
- Classify the update: patch, minor or major. Majors also carry the `major` label.
- Run the repo's static checks against the PR branch, cloned into a temp dir. Its `CLAUDE.md` names them. If the
  repo has CI, its `statusCheckRollup` is the evidence. `infra` and `k8s-deployments` have no CI:
  - `k8s-deployments`: `helm lint` and `helm template` on each changed chart.
  - `infra`: a lookup-only Renovate dry run, plus whatever its `CLAUDE.md` names for the files touched.
- If a PR changes what runs on a cluster (a minor or major chart or app bump), static checks are not enough. Verdict
  is hold until it has been deployed; see *Deploying a PR* below.
- A check that could not run is a gap, not a pass. Say which check and why.

## 3. Report

Sort every PR into one of two groups, then list dashboard items waiting for approval.

**Low-hanging fruit.** A PR belongs here only if all of these hold:
- patch or minor, no `major` label;
- `statusCheckRollup` fully green, or no CI in the repo and the static checks from step 2 pass;
- release notes for the whole range show no breaking changes, removals, deprecations or minimum-version bumps;
- no cluster impact: not a minor or major chart or app bump in `k8s-deployments`.

**Major or breaking.** Everything else, in this order: majors, breaking changes in the notes, failing checks,
changes that need a deploy test, then gaps (a check that could not run).

One line per PR in each group: `repo#n`, update type, verdict (merge / hold / close), and the one piece of evidence
behind it. For each PR in the second group, say why it is not low-hanging fruit. Finish by offering to start one
`renovate-merger` agent per repo for the low-hanging group only. Do not start them without approval.

## 4. Act only on explicit approval

- Merge: run `.claude/skills/renovate/merge-ready.sh <repo> <n>` first, then `gh pr merge <n> -R <repo> --squash` only on
  exit 0. `infra` and `k8s-deployments` merge like any repo once the user approves, with or without a deploy test
  (*Deploying a PR*). Report the missing test as a gap.
  `merge-ready.sh` also requires a green `validate` check (`helm lint` + `helm template`) on any `k8s-deployments` PR
  that touches `charts/`. GitHub cannot enforce it there (private repo, Free plan), so this gate is the only enforcement.
- Approve a held update: edit the dashboard issue body and tick its `- [ ] <!-- approve-branch=... -->` box. Renovate
  opens the PR on its next run.
- Rebase or retry a PR: tick its `- [ ] <!-- rebase-branch=... -->` box in the dashboard issue, then start a run.
- Merging more than one PR: ALWAYS spawn one `renovate-merger` agent per repo, in parallel, after approval. NEVER
  merge a batch by hand. The agent runs `merge-ready.sh` (this directory) before each merge; a PR passes only when
  that script exits 0. Never merge a PR that fails it.
- Merge without `--delete-branch`: the `delete-branch-on-merge` job sets the repo setting, and agents' branch deletes
  get denied by the permission classifier.
- Close: `gh pr close`. Renovate then ignores that version. A newer version opens a new PR.
- Start a run early: `gh workflow run renovate.yaml -R bradfordwagner/renovate`. Add `-f repository=<owner/name>` to
  process one repo; the run is titled `renovate <owner/name>` and runs in parallel with runs for other repos.

Never push commits to a `renovate/*` branch. Renovate stops updating a branch someone else has modified. If a PR
needs a manual fix, close it and make the change in a normal branch.

## 5. Stats

After a merge session, or when the user asks for "nerd stats", run
`python3 -I .claude/skills/renovate/ci-stats.py --since 6h` (add `--repos <owner/name> ...` to limit it). It reads the
repos from `config.js` and prints runs, jobs, PRs merged, queue wait, job time and slot use. Pass `--since` as `Nh`,
`Nd` or an ISO time. It takes about 10 seconds per repo, so run it in the background for the full list. Report the
numbers as printed. State that the Free plan caps a user account at 20 concurrent jobs: when peak concurrency hits the
cap, queue wait is a throughput limit, not an agent fault.

## Deploying a PR

This skill runs from the `renovate` repo, which cannot deploy anything. A `local` pool claim is keyed by session
directory, and `task local_apply` runs from a `k8s-deployments` worktree on the branch it deploys. So a deploy needs
its own session:

1. `sessions adopt renovate/<branch>` and pick `k8s-deployments`. The session's worktree is the Renovate branch,
   which Renovate has already pushed, so Argo CD can sync it.
2. `sessions add` `infra`, and claim a pool cluster from its `k3d/local/` (`task create`).
3. Follow the *Testing a change* section of `k8s-deployments`' `CLAUDE.md`: `task local_apply`, then
   `task local_status`. Never use `dev` or a remote cluster.

Report the result back here, then merge from this repo.
