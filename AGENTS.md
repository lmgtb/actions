# AGENTS.md: lmgtb/actions

Shared GitHub Actions workflows that other repositories call, pinned to a release. `README.md` covers how releases are tagged and how each workflow is called.

## Requires Human Label

A PR carries the `requires human` label when Leo has to do something before it can merge, beyond merging it. A PR he can merge as it stands doesn't get the label, since every PR waits on his merge anyway. Add it as soon as such a step is known, whether you opened the PR or picked it up later, for example when it needs:

- a decision from him, or his answer to a question the PR raises
- a draft that he has to mark ready for review
- a manual step before the merge, such as setting a secret with `agenix -e`, making or rotating a token, or running something by hand
- a change in one of his own accounts or settings that the PR depends on

Steps he does after the merge don't count; list those in the PR description instead. End the PR description with a `## Requires human` section holding a checklist of what he needs to do before the merge: GitHub task-list items (`- [ ]`), one concrete step per line, with the exact command where there is one (for example ``- [ ] Run `agenix -e secrets/foo.age` and push the result to this branch``). Tick an item (`- [x]`) once it is done, and keep the list current as the steps change. Take the label off once every item is ticked and the PR can merge as it stands, and put it back if a new step comes up. With the GitHub REST API: `POST repos/{owner}/{repo}/issues/{number}/labels` with `labels[]=requires human` adds it, and `DELETE repos/{owner}/{repo}/issues/{number}/labels/requires%20human` removes it.
