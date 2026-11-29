# actions

Shared GitHub Actions workflows, kept in one place so each repository calls them instead of carrying its own copy. The repository is public because GitHub only lets a private repository's workflows be called by repositories of the same owner.

## Workflows

### Label merge conflicts

[`.github/workflows/label-merge-conflicts.yml`](.github/workflows/label-merge-conflicts.yml) keeps a `merge-conflict` label on every open PR that conflicts with its base branch, and posts a comment each time a PR goes into conflict (a Claude Code PR subscription wakes on new comments, not on labels). It edits that comment and takes the label off once the PR merges cleanly again. The file's header explains when it runs and why.

Inputs:

| Input | Required | Default | What it is |
| --- | --- | --- | --- |
| `runs-on` | yes | | The job's `runs-on` as JSON: `'"ubuntu-24.04"'`, or `'["self-hosted", "my-label"]'` |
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
    uses: lmgtb/actions/.github/workflows/label-merge-conflicts.yml@<commit SHA> # <version>
    permissions:
      pull-requests: write # read PRs, change their labels, comment on them
    with:
      runs-on: '"ubuntu-24.04"'
```

`pull_request_target` is needed because GitHub doesn't run `pull_request` workflows for a PR that has a merge conflict. It's safe here because the job checks out nothing and runs no repository code.
