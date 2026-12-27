# actions

Shared GitHub Actions workflows, kept in one place so each repository calls them instead of carrying its own copy. The repository is public because GitHub only lets a private repository's workflows be called by repositories of the same owner.

## Versions

Releases are tagged `vMAJOR.MINOR.PATCH`, automatically: [`release.yml`](.github/workflows/release.yml) tags each push to `main` from its Conventional Commit type (`feat` minor, `fix` or `perf` patch, `!` or a `BREAKING CHANGE` footer major; `ci`, `docs` and the like no release). Callers pin a workflow to the tag's full commit SHA, with the tag in a comment (`@<sha> # v1.0.0`), so a change here reaches a caller only through a reviewed bump PR, which Renovate opens. Mark a change a caller has to adapt to, such as a new required input, as breaking (`feat!:`), so it gets a new major version.

## Workflows

### Label merge conflicts

[`.github/workflows/label-merge-conflicts.yml`](.github/workflows/label-merge-conflicts.yml) keeps a `merge-conflict` label on every open PR that conflicts with its base branch, and posts a comment each time a PR goes into conflict (a Claude Code PR subscription wakes on new comments, not on labels). It edits that comment and takes the label off once the PR merges cleanly again. The file's header explains when it runs and why.

Inputs:

| Input | Required | Default | What it is |
| --- | --- | --- | --- |
| `runs-on` | no | `'"ubuntu-26.04"'` | The job's `runs-on` as JSON, for a caller that can't use the default: a quoted label, or a label list such as `'["self-hosted", "my-label"]'` |
| `label` | no | `merge-conflict` | The label kept on conflicting PRs |

Call it from `.github/workflows/label-merge-conflicts.yml` in your repository:

```yaml
name: Label merge conflicts

on:
  push:
    branches: [main]
  # Runs the base branch's copy of this file and never touches PR code.
  pull_request_target: # zizmor: ignore[dangerous-triggers]
    types: [opened, reopened, synchronize, ready_for_review, edited]
  workflow_dispatch:

permissions: {}

jobs:
  label:
    name: Label conflicting PRs
    uses: lmgtb/actions/.github/workflows/label-merge-conflicts.yml@<commit SHA> # v1.0.0
    permissions:
      pull-requests: write # read PRs, change their labels, comment on them
```

The job runs on the newest GitHub-hosted Ubuntu, pinned by version. If your account can't start GitHub-hosted jobs, pass your own runner:

```yaml
    with:
      runs-on: '["self-hosted", "my-label"]'
```

`pull_request_target` is needed because GitHub doesn't run `pull_request` workflows for a PR that has a merge conflict. It's safe here because the job checks out nothing and runs no repository code.

### Requires human

[`.github/workflows/requires-human.yml`](.github/workflows/requires-human.yml) fails a check while a PR carries the `requires human` label, and passes once the label comes off. The label means a person has to do something before the PR can merge, beyond reviewing and merging it, such as making a decision, or setting a secret or running a migration that the merge would break without. A PR that can merge as it stands doesn't carry it, even when someone has setup to do after the merge, such as creating an account, adding a key or allowing a network host. Make the check required in a branch ruleset if the repository should refuse to merge such a PR, rather than only show it red. The file's header explains when it runs and why.

Inputs:

| Input | Required | Default | What it is |
| --- | --- | --- | --- |
| `runs-on` | no | `'"ubuntu-26.04"'` | The job's `runs-on` as JSON, for a caller that can't use the default: a quoted label, or a label list such as `'["self-hosted", "my-label"]'` |
| `label` | no | `requires human` | The label that fails the check while it's on the PR, or several separated by commas, any of which fails it |

Call it from `.github/workflows/requires-human.yml` in your repository:

```yaml
name: Requires human

on:
  # Runs the base branch's copy of this file and never touches PR code.
  pull_request_target: # zizmor: ignore[dangerous-triggers]
    types: [opened, reopened, synchronize, labeled, unlabeled]

permissions: {}

jobs:
  check:
    name: Requires human
    uses: lmgtb/actions/.github/workflows/requires-human.yml@<commit SHA> # v1.1.0
    permissions:
      pull-requests: read # read the PR's labels
```

Pass `runs-on` the same way as for the merge-conflict workflow if your account can't start GitHub-hosted jobs.

`pull_request_target` runs the base branch's copy of your workflow, so a PR can't drop or weaken its own check, and it also runs for a PR that has a merge conflict. It's safe here because the job checks out nothing and runs no repository code. The check then shows as `Requires human / No requires human label`.

To hold PRs on more than one label, such as `requires agent` for a step an agent takes before the merge, list them under `with:`, separated by commas:

```yaml
    with:
      label: requires human, requires agent
```

One job checks them all, and fails with an error for each label the PR carries. The check is named after them, so with `name: Requires human or agent` it shows as `Requires human or agent / No requires human, requires agent label`. A label whose own name has a comma can't be checked.
