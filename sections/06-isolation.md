## 6. Isolation

The foundry's value is who does not see what. Break the barrier and the later stage is theater.

| Role | Sees | Never sees |
|---|---|---|
| Builder | Spec, repo, own tests, shared decisions | Hidden scenarios, judge notes, other agents' private reasoning |
| Code Check | Spec, frozen diff, enough surrounding code to judge the diff | Builder reasoning, hidden scenarios, judge notes |
| Behavior Check | Running app, hidden scenarios, the observable sentences in the spec | Builder reasoning, the builder's test list as a script, judge notes |
| Verifier | The finding list, the frozen head, the spec | A mandate to "fix what you can while you are here" |
| Judge | Spec, both reports, check results, model identities, verifier tags | Builder reasoning, a transcribed verdict nobody emitted |
| Human | One escalation packet | A chain-of-thought dump standing in for a decision |

Fresh context each time. Do not tell the next role what to expect, except the artifact and the question. Anchoring is how a critic rubber-stamps a thin flag, or caves to a confident rebuttal with no code.

Reviewers do not edit the artifact. The judge does not edit the artifact. The artifact is frozen for the round. If the bytes change, the round is void for those bytes. Re-bind to the new head. Do not argue the old mechanism against the new file.

### Code Check

Flag bugs, edge cases, and logic errors. Not style. Every flag cites a line or snippet on the frozen head. If you cannot cite it, it is a question, not a flag. Questions are listed apart from flags.

Also answer: what did this diff still get wrong that a narrow reading would miss? Happy-path tests, a twin file that was not updated, a matcher that accepts a case the spec refuses.

End with exactly one line: `APPROVE` or `NEEDS_CHANGES: <one line>`. A hedge is a malformed review. Bounce it. Do not interpret it into a pass.

Grade the named range. A branch cut while the default branch moved can make a three-dot diff against the default branch thousands of unrelated lines. That view approves code this change did not write, or times out and lands no verdict.

Grade the tip of a series, not an intermediate commit. A defect a later commit already repairs is not a current defect. Say which later commit repaired it.

### Behavior Check

This role exists because the builder will pass the tests they wrote.

- Scenarios are written from the spec, not from the builder's tests.
- They are stored where the builder's context cannot read them.
- They include at least one negative case the happy path does not cover.
- On auth, money, data loss, privacy, or a public contract, include one case for the premortem: how a wrong fix makes things worse.
- The builder is told that behavior will be checked. The builder is not told the scenario text.
- If a scenario leaks into a builder brief, that scenario is burned. Write a new one. Do not count the leaked run.

Run the app. Do not grade a screenshot of a different commit. Do not grade a function the bench calls if the contract is about a different call the running app actually makes. Prove which file the test loaded. A candidate copy the loader never imported is not the artifact.

A hand-shaped fixture is not the producer. Extract the function that emits the claimed row, run it on the committed input, and feed *that* row to the checker. A fixture can pass while the producer emits a different row.

### The judge does not re-try the builder's homework

The judge binds a verdict. The judge does not average, does not rescue a missing review, and does not read the builder's story to break a tie. Weight, in order: a reproduced failure, a citation on the frozen head, a check result on this head, a narrative. Narrative alone does not move the verdict.

---

