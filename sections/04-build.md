## 4. Build

### Authorization is per side effect

A request to draft is not permission to commit. A commit is not a push. A push is not an open pull request. An open pull request is not a merge. Checks passing are not a merge. Name the exact next side effect. Do not infer the rest.

Cloud agents may push working branches. They do not push the default branch. A pull request or a merge happens only when a human names that exact pull request.

### The brief the builder receives

- The spec, including non-goals and human-owned rows.
- Shared decisions, verbatim.
- The base branch, proven from the remote, not assumed.
- Done means: the acceptance checks, the negative control, and the receipt shape.
- Stops: do not edit the hidden-scenario store, do not review your own work, do not open a second pull request, do not merge.
- What the builder does **not** receive: hidden behavior scenarios, the judge's notes, any other agent's private reasoning.

### While building

- Touch only the lines the end state needs.
- No drive-by format, rename, or dependency bump.
- No speculative abstraction.
- Reuse an existing helper before adding one.
- Add the smallest test that fails without the change.
- After moving a symbol, parse the file you moved it *from*. A green suite on the new module does not prove the donor file still parses.
- A comment is not the branch. If the executable path still returns the old answer, the change is not done.
- Do not invent the data the fix wishes existed. If the record has no field, say so and stop. Do not fetch a value nothing stores.

### The negative control

A new test that passes with the fix and was never run without the fix proves nothing.

1. On the base tree, the new test file is absent.
2. On the rejected head, restore only the pre-fix source, keep the new test, and confirm the failure is the assertion you intended.
3. Restore the fix. The work tree is clean. The test passes.

Report both results. "Passes" alone is not the control.

If the suite count differs from the count you expected, your harness is wrong. Fix the harness before you grade the code. A guessed test id, a missing sibling module, and an env var you grepped for but never set are harness bugs. They are not product bugs.

### Retries amend the same pull request

Round 2 does not open a second pull request. Two pull requests on one head make the reviewer's file list a lie. Fast-forward the existing branch. Keep the prior round's log. Add a row per prior finding: confirmed, false positive, or moot, with the receipt.

---

