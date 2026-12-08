## 3. Bitter pill, bitter lesson, compound engineering

These three are easy to mix up. They answer different questions.

### Bitter pill — do not over-instruct

Less scaffolding produces better output. Every standing rule should survive this test: *would a smarter model make this unnecessary?* If yes, it is scaffolding. Cut it.

Ask of every rule you are about to put in a skill:

1. Does a competent model already do this without being told?
2. Does it contradict another rule?
3. Is it already said elsewhere?
4. Was it added for one bad output that has not recurred?
5. Is it vague enough to mean something different every run?
6. Does it script the model's *how* instead of naming *what done looks like*?

Cut restatements of default behavior, personality scales, and process theater. Resolve contradictions. Merge duplicates.

Four kinds of *how* are allowed to stay. Everything else should be a *what*:

| Keep-class | Why it stays |
|---|---|
| Safety gate | Confirmation before a destructive or external side effect. |
| Verified gotcha | A non-obvious failure that competent models still miss, with the measurement that catches it. |
| Tool contract | The exact command, flag, or API shape that is wrong if paraphrased. |
| Output contract | The verdict shape the next stage must parse. |

A one-off miss becomes a rule only if the failure class is real and the check is mechanical. A sentence that says "remember this" is not a check.

### Bitter lesson — measure, do not folklore

When a check can be a measurement, do not replace it with a prose heuristic.

General methods that scale beat hand-kept stories: run the test, hash the file, diff the trees, reproduce the failure, read the line at the reviewed commit. A clever rule that drifts is worse than a dumb probe that still fails when the bug is present.

This is why the foundry trusts repo checks and hidden scenarios over the builder's narrative. The narrative is the thing under test.

### Compound engineering — a miss becomes a check

The loop is: brainstorm, plan, work, simplify, review, compound.

Spend the weight on planning and review, not on manufacturing motion. An empty queue is not fixed by inventing reviews. A review no one will use is waste.

A lesson is closed only when it lives where the next run will load it, as a check that fires at the moment the mistake can happen. A note, a chat apology, and a "we learned" line do not close it.

If the same trap happens twice, the second close is a mechanical check, not a longer paragraph. Prose already failed.

After a verdict, record only the rule a future run can execute. Do not archive the incident.

Suggested split across skills, so compound does not bloat the always-on prompt:

| Skill job | Loads |
|---|---|
| Getting started | The one rule, isolation, no silent pass, dashboard truth. |
| Spec and split | Section 2. |
| Build | Section 4. |
| Repo checks | Section 5. |
| Code Check and Behavior Check | Sections 6 and 7, the role each one needs. |
| Judge and escalate | Sections 8 and 9, plus the verdict grammar. |

On-demand references hold the long gotchas. The always-on skill holds the gate that fails closed if the reference is skipped.

---

