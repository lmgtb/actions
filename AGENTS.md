# AGENTS.md: lmgtb/actions

Shared GitHub Actions workflows that other repositories call, pinned to a release. `README.md` covers how releases are tagged and how each workflow is called.

## Requires Human Label

A PR carries the `requires human` label only when Leo has to do something before it can merge, beyond reviewing and merging it. Every PR waits on his review and merge anyway, so a PR he could merge as it stands, without anything breaking, doesn't get the label, even when he has setup to do afterward. Add it as soon as such a step is known, whether you opened the PR or picked it up later, for example when the PR:

- waits on a decision from him, or his answer to a question it raises
- is a draft that he has to mark ready for review
- would break something if it merged before he acts, such as a secret that the deploy on merge reads, or a manual migration that has to run before the new code goes out
- depends on a change in one of his own accounts or settings that has to be in place when it merges

These never earn the label:

- Reviewing or approving the diff, even when it changes dependencies, CI, a spec or a CODEOWNERS path, or needs his approval to merge.
- Setup that only matters for using the change after it merges, such as creating an account, adding a secret or API key that nothing reads until someone runs the new code, allowing a network host, or a first live run.
- A step an agent can do itself.

To decide, ask: if Leo merged this PR right now and did nothing else, would anything break? If not, leave the label off.

End the description of a labeled PR with a `## Requires human` section holding a checklist of what he needs to do before the merge: GitHub task-list items (`- [ ]`), one concrete step per line, with the exact command where there is one (for example ``- [ ] Run `agenix -e secrets/foo.age` and push the result to this branch``). Put steps he does after the merge in an `## After merge` section instead, in the same checklist form; that section never brings the label with it. Tick an item (`- [x]`) once it is done, and keep the lists current as the steps change. Take the label off once every `## Requires human` item is ticked and the PR can merge as it stands, and put it back if a new step comes up. With the GitHub REST API: `POST repos/{owner}/{repo}/issues/{number}/labels` with `labels[]=requires human` adds it, and `DELETE repos/{owner}/{repo}/issues/{number}/labels/requires%20human` removes it.
