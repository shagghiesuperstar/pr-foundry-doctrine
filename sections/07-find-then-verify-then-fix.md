## 7. Find, then verify, then fix

This is the rule that stops a loud reviewer from wasting the builder, and stops a confident builder from shipping a false fix.

A finding is a claim. It is not a defect until someone else reproduces it.

### Why the extra step exists

A high-recall reviewer will flag real bugs and will also flag ghosts. Sending every flag back to the builder burns a retry, and the "fix" for a ghost often breaks a real path. A high-precision verifier confirms the finding. The builder receives only what was confirmed.

The verifier is not the builder's family and not the reviewer's family. Same family is self-review. If no legal third family is available, do not grade. Escalate.

The verifier is read-only. No commit, push, merge, or comment-as-verdict on the pull request. The verdict is the tag list.

### Tags

Every finding gets exactly one:

| Tag | Means | What happens |
|---|---|---|
| CONFIRMED | The verifier reproduced the bad behavior on the frozen head. | Goes to the builder, quoted, with the constraint. |
| FALSE_POSITIVE | The verifier showed the claim is wrong, with the evidence. | Does not go to the builder. Stays in the log. |
| UNCLEAR | The verifier could not reproduce or refute it, and says what is missing. | Does not become a fix by invention. |

All false positives means the review does not block on those rows.

UNCLEAR on a high-blast path — money, auth, data loss, privacy, security — is not waived. Treat it as blocking until it is reproduced or refuted. Do not guess a fix.

UNCLEAR elsewhere stays unclear. A truncated list is not completed by a plausible row. Name the gap. An absent row is `UNCLEAR: text absent`.

### Grade the reviewer's list

The verifier grades the findings they were given. Substituting their own list makes the gate a no-op. Locate by symbol. Inherited line numbers are hints, and they go stale. Say "measure this, do not inherit it" when the premise looks wrong.

Cite only lines you opened at the reviewed commit. After a context compaction, re-open the function before you file. A remembered body is not a citation. A docstring, a comment, or a sentence quoting the old defect is not current behavior.

A quote-shaped search hit inside the row that quotes the bug is not the bug.

### What confirmation requires

- The mechanism, shown on the frozen head, by a command whose output you paste.
- The file identity: path, and a hash if the claim is about bytes. Grade the file the loader imported, not a sibling with the same name.
- Fail-before, when the claim is "the new test catches it": the test fails on the unpatched artifact for the intended assertion, and passes after. A base failure of a file that does not exist yet is the wrong control. Absence on base, failure on the rejected head, pass on the new head.
- A mutation that only deletes the barrier is the easy half. Also keep the anchor and move the property it protects. If that arm still passes, the test is guarding the wrong thing.
- A reproduced mechanism with zero current victims is still confirmed if the path is live. The victim count falsifies the damage story, not the defect. Report both. The fix still matters.
- A finding whose mechanism is real at an intermediate commit and gone at the tip is a false positive for this head. Name the commit that repaired it.
- A confirmed finding outside the reviewed delta is not a rework of this pull request. Do not smuggle it into this retry.

### Verify the remedy, not only the finding

"Confirmed, and apply this patch" is two claims. The second is the one that gets installed. A patch can trade one false positive for two false negatives and still look measured.

Replicate the proposed remedy before it enters the fix brief. If it fails the control, the brief tells the builder to build a discriminator and paste the matrix. It does not say "import the recommended patch."

A guard the producer cannot trip is not a fix. Intersect the guard's predicate with the producer's actual output. An empty intersection means the guard never fires on the failing path. Do not approve it as the remedy.

### Opposing verdicts

Two verdicts on one head that disagree are a verification trigger. They are not a tie. No averaging. No seniority. A third family rules, or the pull request escalates.

### Send-back content

The fix brief quotes only confirmed findings. It names what must not be re-shipped. "Fix the comments" sends the builder back to an earlier round's list.

Sort before sending:

| Bucket | Who |
|---|---|
| The defect is in code the builder can change in the repo | Send back. |
| The defect is pull-request metadata, base branch, or a merge conflict the sandbox cannot finish | Not a builder task. The driver does it, or escalate. |
| The spec tagged it for a human, or the fix chooses between two acceptable behaviors | Escalate. Do not put it on the fix brief. |
| Needs a credential, a spend, or a publish | Escalate. One question. |

If a prior round already implemented a human-tagged row, revert that hunk and record `NEEDS_DECISION`. A reviewer does not get to make the business call by confirming a code smell.

### Re-review the new head

A retry is not closed when the diff matches the finding's words. Re-review the new head. A fix that removes a bad call at one site and leaves the sibling is the same bug. Lockstep copies of one rule — client and server, two apps, two files — are one artifact. A test on one half does not clear the other.

The re-review binds to the new head. A hardcoded commit from the previous round is stale the moment the branch moves. Read the head before and after.

---

