# AGENTS.md: lmgtb/actions

Shared GitHub Actions workflows that other repositories call, pinned to a release. `README.md` covers how releases are tagged and how each workflow is called.

## Requires Human Label

A PR that can't merge until Leo does something carries the `requires human` label, so he can filter for everything that waits on him. Add it as soon as your own part is done and what is left before the merge is his, whether you opened the PR or picked it up later. That includes when it needs:

- his review, approval or merge (any PR an agent may not merge itself, including each PR in a stack)
- a draft marked ready for review
- a manual step, such as `agenix -e` on a secret, a new or rotated token, or a deploy or rebuild by hand
- a decision, or an answer to a question

Say in the PR description or a comment what he needs to do, so the label never stands alone. Take the label off once nothing waits on him, for example after he has done the manual step and the PR waits only on CI or on you, and put it back if he is needed again. With the GitHub REST API: `POST repos/{owner}/{repo}/issues/{number}/labels` with `labels[]=requires human` adds it, and `DELETE repos/{owner}/{repo}/issues/{number}/labels/requires%20human` removes it.
