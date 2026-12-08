## 5. Repo checks run first

Reviewers do not start until the repository's own checks have been *read* on this head.

### Observed, or unknown

- A check passed only if this run read a pass on this commit.
- An unreadable rollup is UNKNOWN. "No failures seen" plus an empty or forbidden response means nothing was read.
- A successful workflow on a different commit is not this head.
- "N checks green" means jobs on this head, not workflow runs in general. A workflow can succeed while a job inside it was skipped.
- If every workflow excludes this diff by path, say path-skipped. That is not a failure and not a pass. If a workflow includes the diff and no run exists, the checks are unverifiable.

### Compare sets, not vibes

A base-vs-head number is a verdict only when the two trees are the same shape: same checkout scope, same lockfile blob, same installed tree.

Set-diff the failures:

| Set | Meaning |
|---|---|
| Only on the head | Regression. |
| On both | Pre-existing. Not this change's defect unless the spec claimed to fix it. |
| Only on the base | What this change made pass. |

A count that moves between two runs of the same head is flaky. Record the failing set, the exit code, and the head. Do not treat the number as a fact.

Do not report that a patch fixed tests that fail more on the unpatched tree. Restore one file at a time if you need the cause. The file whose restore brings the reds back is the cause.

### A required check going red

Confirm it is actually required before treating a reviewer's "required" as fact. Then keep the defect closed:

- If a guard fails because it does not recognize a middleware this change registered, extend the guard by identity. Do not delete the registration.
- If an assertion fails because a field was added on purpose, update the assertion. Do not drop the field. A sibling test that goes red without the field is the proof the field is the mechanism.
- A handoff that ran only the new spec does not clear a required job. The control is that job red at the rejected head and green at the new head, with the run id quoted.

### A green suite can still miss the bug

A suite that never enters the broken cell cannot clear that cell. Name the cell. If the report's scenario is "present but broken" and the suite only covers "absent", the suite is the wrong instrument.

---

