## 8. The judge

The judge answers one of three words. Anything else is malformed and does not count.

| Verdict | When |
|---|---|
| MERGE_READY | Checks on this head were read and pass, or are path-skipped with that said; both reviews reported; no unresolved confirmed finding; no blocking unclear on a high-blast path; the model that answered is a different family from the builder; the head in the verdict is the head that was reviewed. |
| SEND_BACK | One or more confirmed findings, retries remaining, and the fix is engine-owned. |
| ESCALATE | Anything that must not be turned into a quiet pass or a quiet fix. |

Escalate, do not improvise, when:

- No judge answer arrived. Waiting is not merge-ready.
- The served model family matches the builder's family. The requested model is irrelevant if a different one answered.
- The served model cannot be proven. A silent fallback voids the verdict.
- A review is missing, timed out, or ended without the one verdict line.
- Repo checks on a required path are UNKNOWN.
- Reviewers disagree and verification did not settle it.
- Retries are exhausted.
- A row is human-owned.
- The inner review loop cannot converge. Do not force consensus.
- The only "approval" is the builder's own "reviewed and approved."

`LGTM`, `looks good`, an empty approve, and a parenthetical with no verdict word are not verdicts.

### Model identity

Record the model that answered, not the model that was requested. Check it before trusting the verdict. If the foundry cannot choose a model for a cloud judge, skip that option. Do not pretend it ran.

Same family as the builder: escalate. Do not retry the same family and hope the wording differs.

### No answer

No answer is never a pass. The dashboard shows awaiting judge until a real verdict arrives. A timeout, a cancelled wait, and an empty form are silence. Silence does not authorize a merge, a publish, or a spend.

### Inner disagreement, if you run a critic under Code Check

Optional, for changes where a single pass is too cheap for the risk. Cap it. Do not make it the default on a typo.

The critic sees the reviewer's flags and is asked what the reviewer did not flag. The critic ends with exactly one of:

- `AGREE`
- `DISAGREE_EVIDENCE: <citation that contradicts the flag>`
- `DISAGREE_CONCERN: <what the review missed, with file:line>`

On agree, flags stay as they are. On evidence, the flag is revised from the cited code. On concern, the flag stays or drops only with a citation. A concern without code is not grounds to drop a flag, and not grounds to keep one.

Cap the inner loop. If it does not converge, escalate. Do not manufacture agreement.

Disclose the cost when you run the full loop. It is several times a single pass. Skip it for a trivial change, and log the skip on the dashboard with the reason. An unlogged skip is a missing review.

### Verdict grammar

The dashboard parses this. A missing field means the verdict did not happen.

```text
VERDICT: MERGE_READY | SEND_BACK | ESCALATE
HEAD: <full commit>
SERVED_MODEL: <model that answered>
SERVED_FAMILY: <family>
BUILDER_FAMILY: <family>
RETRIES: <n>/3
CHECKS: PASS | FAIL | UNKNOWN | SKIPPED
CODE_CHECK: APPROVE | NEEDS_CHANGES | MISSING
BEHAVIOR_CHECK: PASS | FAIL | MISSING
CONFIRMED: <ids or none>
FALSE_POSITIVE: <ids or none>
UNCLEAR: <ids or none>
WHY: <one line>
```

Family match, missing `SERVED_MODEL`, or `VERDICT` absent: the stored result is ESCALATE, even if some other sentence says ready.

A widening of a matcher or allow-list is not graded by "still refuses everything it used to refuse." A widening fails that test by design. The pass condition is: nothing previously accepted became refused, and every refusal that became an accept is named. On an approval gate, a disagreement recorded as approval is the expensive error. Withhold merge while any such flip remains.

---

