# Workflow Sync

Add `# sync -> owner/repository` to workflow under `.github/workflows/` to add target.

Merge workflow changes to `main`, then cut a release tag. The `Sync workflows` GitHub Action runs automatically when a `v*` tag is pushed, propagating the release's changes and opening generated PRs; it can also be dispatched manually.

## Referencing reusable workflows and actions

Inside a synced workflow, reference anything from this repository by relative path (`./`)
or GitHub's self-repository syntax (`$/`):

```yaml
uses: ./.github/workflows/_close-jira.yaml
```

Do not pin `mongodb/apix-action/...@<sha>` by hand. Sync rewrites each `./` or `$/` reference
to a permalink when it writes the file into a target, pinning every reference in the run to
the highest `v<number>` release tag. The tag travels with the pin as a trailing comment
(`@<sha> # v18`), so the reference stays immutable while dependabot has a version to bump.

A run ships the release's content: both the caller bodies written to targets and the pins
inside them come from the latest tag, not from the dispatched commit. So a run that only moves
`main` rewrites nothing and opens no pull request, and targets move only when a new tag is cut.
Merge changes and cut a tag before the run picks them up: a caller that passes an input the pinned
release's reusable workflow does not have fails at runtime in every target.

A `./` or `$/` reference that does not exist fails the run rather than shipping a broken
`uses:`, since the unrewritten form would resolve against the target repository.

A reusable workflow (`_*.yaml`) is not copied into targets — the synced caller reaches it by
permalink. GitHub resolves `./` inside it against the caller's workspace, so a reusable
workflow cannot use `./`; use the self-repository syntax (`$/`) instead, which resolves to
this repository at the running commit, as `_close-jira.yaml` does for `transition-jira`.

## Removing a workflow from a target

Remove the `# sync -> owner/repository` header to stop syncing to that target, or delete the workflow entirely to retire it everywhere. The next sync run deletes the copy from each affected repository and lists it under `Actions removed` in the generated PR.

Each run sweeps every repository the app is installed on, not just current targets, so a repository dropped from every header is still cleaned up. Repositories are inspected over the API and only cloned when they actually need a change.

Only files carrying the generated `# synced from apix-actions/...` marker are removed, so workflows a target repository owns itself are never touched.

The owner matrix is built by listing the app's installations, so an owner is swept even once all of its workflows are retired.

A run that finds no syncable workflows at all refuses to sync, so a misconfigured workflow directory cannot be mistaken for "everything retired".

# Dependabot post-update task

`_dependabot-jira.yaml` runs a repository's `.github/dependabot-post-update.sh` (when present)
before enabling auto-merge on a Dependabot PR. The script is repository-owned, so sync never
writes or removes it; repositories without the file skip the step.

The caller triggers on `opened` and `synchronize`, so a Dependabot rebase or recreate
regenerates the derived files too. The job needs two gates. The PR author must be
`dependabot[bot]`: an actor check cannot tell a Dependabot PR apart from the sync pull requests
this app opens. The actor must be `dependabot[bot]` or this app's own bot, so that a push to
the branch by anyone else starts no run, while the run this app's own post-update commit
triggers still qualifies. That follow-up run is the one that enables auto-merge, because only by
then has the PR head caught up with the commit that was just pushed. The script itself still runs
only for `dependabot[bot]`, so that
follow-up run does not regenerate a second time, and a run that pushed a commit skips enabling
auto-merge so that only the settled head's run arms it. Two further guards
make the re-runs safe: the ticket, comment, and `auto_close_jira` label steps are skipped once
the PR already carries the tracking comment, so no duplicate tickets are filed — the check reads
the PR's current comments rather than the event payload, which a re-run freezes at run-creation
time, and a per-PR `concurrency` group serializes the `opened`/`synchronize` runs; and every
commit in the PR must be authored by `dependabot[bot]` or by this app's own bot and signed by
GitHub, so a write-access user cannot smuggle a commit onto a Dependabot branch and have it
auto-merged and executed.

The script only edits files in the checked-out PR branch — no git commands. The workflow stages
the result, writes the commit message, and creates the commit through the GitHub API
(`createCommitOnBranch`), so GitHub signs it and it shows as Verified.

Merging only enables auto-merge (`gh pr merge --squash --auto`), so GitHub waits for the required
status checks and the required review before merging. The app does not approve the PR, so the
required review must still come from a human code owner; pending security approval to let apix-bot
satisfy that review, the workflow arms auto-merge and stops there. This replaces an earlier
approach that waited for the required checks inside the workflow and merged directly, which the base
branch policy rejected.

One repository variable (Settings → Variables) configures it:

- `DEPENDABOT_COMMIT_MESSAGE` — commit headline; defaults to `chore: regenerate derived files`.
