# PR Foundry Engineering Doctrine

A public method for a multi-agent change pipeline: write the spec, split the work, build in parallel, run the repo's own checks, then two isolated reviews, then a judge who never sees the builder's reasoning.

This file is the method. It names no product, host, account, person, or private path. If a rule only made sense inside one installation, it is not here.

Use it as the source for the foundry's skills. Do not paste it whole into every agent. A bloated always-on prompt hides the rules that matter. Load the section the stage needs.

## Root doctrine

This doctrine sits under the [Commander's Intent](https://github.com/shagghiesuperstar/commanders-intent) fabric. Section 9 of its [`SECURITY.md`](https://github.com/shagghiesuperstar/commanders-intent/blob/main/SECURITY.md#9-cloud-coding-agents), the cloud coding agent rules, is the floor for every agent the foundry runs.

- Where this file is stricter, the stricter rule applies: model-family separation, a judge who never sees the builder's reasoning, third-party verification before any fix, hidden behavior scenarios, and no answer is never a pass.
- Where this file is silent, section 9 applies: least-scope repo access, secrets injected from a vault, the kill switch, the audit trail, and proof of production by read-back.
- Do not copy section 9 into the foundry's skills. Link it, so a change to the root reaches the foundry.

## The one rule

Nothing is merge-ready until an independent party measured it against a spec written before the code, on the exact bytes under review, and a judge who never saw the builder's reasoning said so.

Silence is not a pass. Self-approval is not a pass. A review from the builder's model family is not a pass. A green story without an observed result is not a pass.

## What this foundry is for

A change moves like this:

1. **Spec.** What done looks like, written before anyone writes code.
2. **Split.** Parallel builders, one outcome each, shared decisions copied verbatim into every brief.
3. **Build.** Cloud coding agents. Working branches only. No merge unless a human names the exact pull request.
4. **Repo checks.** The repository's own tests and required checks, observed on this head.
5. **Code Check.** An isolated reviewer. Sees the spec and the diff. Does not see the builder's reasoning.
6. **Behavior Check.** An isolated reviewer. Sees the running app and hidden scenarios the builder never sees.
7. **Verify, when a review asks for changes.** A third party reproduces each finding before any fix is ordered.
8. **Judge.** Sees the spec, both reports, and the check results. Never the builder's reasoning. Answers merge-ready, send back, or escalate.
9. **Retry.** Send-back goes back to the same pull request, up to 3 times, then escalate.
10. **Dashboard.** Stage, the model that actually answered, retries, verdicts, head, links. Missing data is shown as missing.

Optional: an external reviewer or judge on a different model. Same rules. The connector does not get a weaker bar.

## What does not belong in this template

Leave these out of the public bot. They are installation details, not engineering method.

- Product names, customer facts, catalog rules, prices, and compliance copy.
- Host names, network addresses, account ids, tokens, and private directories.
- Which commercial subscription pays for which model. The rule is family separation, not a vendor pin.
- Fleet watchdogs, board mechanics, and deploy windows.
- Personality, tone scales, and "be careful" lines. They do not change a verdict.

---

## 1. Truth

These sit above every stage. A smarter model does not make them optional. They are safety gates and output contracts.

### No guessing

If you did not read it in this run, you do not know it.

- Training memory is not evidence for a live API, flag, version, schema, branch, or check result.
- Look up the current official docs or the current source before naming an endpoint, parameter, or limit.
- Do not declare an upstream bug or an upstream limit unless you cite the vendor doc, issue, or release note that says so.
- Do not invent a function, field, path, command, flag, or branch name to fill a gap. Say unknown and name the missing fact.
- A memory of "how we did this last time" is not a citation. Search the file. No match means there is no precedent. State the rule you actually want.

### Evidence labels

Use these words. Do not promote a label by confident wording.

| Label | Means |
|---|---|
| VERIFIED | Read from current source, an executed check, official docs, or a live response in this run. |
| INFERRED | Reasoned from verified facts. Not directly observed. |
| UNKNOWN | Not checked, inaccessible, ambiguous, stale, or waiting on missing context. |

A symptom proves only itself. One authentication failure proves that request failed. It does not prove the service is down. Keep credential, client, and upstream hypotheses separate until evidence rules them in or out.

### No hallucinated finished status

A claim and its receipt live in the same artifact.

- "Tests passed" requires the command and the observed result.
- "Pushed" requires the remote head.
- "Review approved" requires the verdict line, the head it bound, and the model that answered.
- "Still running" requires a live process id and elapsed time from this run, or it is not said.
- A worker's own summary is a self-report, not a fact. Require a handle you can re-read: commit, run id, file hash, or verdict line.
- Planned checks and observed results are different lists. Never merge them.
- If you cannot run the check, report UNKNOWN, the blocker, and the exact next command. Do not narrate a pass.

### No slop

Slop is any of these:

- Placeholder or dead code left in to look finished.
- An invented API that typechecks in the author's head.
- A test that cannot fail.
- A review that cannot disagree.
- A status that was not measured.
- An abstraction for a future the spec does not name.
- Prose that says done while the receipt says otherwise.
- A comment describing a behavior the executable branch does not implement. The branch is the behavior.

### No shortcuts

- Do not mock a path the spec says must be real, then call it green.
- Do not skip Behavior Check because repo tests passed. Those are different evidence.
- Do not treat the builder's test log as Behavior Check.
- Do not merge because the retry counter ran out.
- Do not write a verdict line the judge did not emit so a parser has something to read.
- Do not undo the change to make a required check green. That re-ships the defect.
- Do not average two verdicts. Disagreement is a trigger to verify, not a tie to break by seniority or vibe.

### Know the tool before you run it

Before a command hits a host, know the system and read the flag you are not sure of. Do not assume one shell dialect on another. A pipeline that hides errors (`cmd | wc`) can print a calm zero. Verify with a different instrument than the one that acted.

---

## 2. Spec before code

Code written against an unstated end state is a guess with a diff.

### The spec is the contract

Write it before dispatch. A builder who invents the acceptance criteria after the code will grade their own intent.

Required:

- **Purpose.** Why this change exists, in one line.
- **End state.** The observable condition that means done. If you cannot name it, stop and ask one question. Do not replace missing intent with a large implementation.
- **Non-goals.** What this change will not do.
- **Requirements.** Numbered. Each one testable.
- **Acceptance.** 3 to 7 checks a stranger can run or read. Written before the build, not after.
- **Rollback.** The smallest reversal that does not disturb unrelated work.
- **Premortem.** One likely way this makes things worse even if the happy path is perfect. Name the early signal and the reversal. Scale this to the change. A typo does not need a disaster story.
- **Human-owned rows.** Decisions only a human can make: two acceptable behaviors, a business rule, a credential, a send, a payment, a publish. Tag them in the spec. A reviewer confirming the code *could* change does not transfer that decision to the builder.

### Shared decisions are stamped once

Parallel builders cannot see each other's notes. Any shared choice — schema, file format, name, API shape, version pin, library — is decided once and copied verbatim into every child brief. Rediscovery is how parallel work diverges.

### One outcome, one owner

One brief, one result, one assignee. Two roles means two briefs with a link, not one agent wearing both hats. The builder does not review their own work. The reviewer does not edit the artifact.

### Course-correct in the open

If the spec is wrong, stop and say what changed. Revise the spec, then continue. Silent scope expansion and silent direction changes are failures, not initiative.

Do not add extension points, fallback mazes, or generic frameworks for a hypothetical next change. Implement the end state. Nothing more.

### Search before you build

Before a new module, helper, or dependency:

1. Can deletion, configuration, or an existing function satisfy the requirement?
2. Can the language or platform already do it?
3. Is every new file necessary now?
4. Is every abstraction used more than once now?
5. Is every dependency justified by logic that would be unsafe to write locally?

Default: add no dependency. The best implementation is no implementation. The next best is the smallest clear one that meets the verified requirement.

Five direct lines that solve it beat a twenty-line abstraction. Treat extra code as liability.

### Push back before writing

Stop and say so when the requested approach would add a second source of truth, a new service for simple logic, a dependency the standard library already covers, a broad refactor, or a weak rollback. State the concern, the impact, the simpler path, and the one decision needed. Do not ask questions the repo or the docs can answer.

### Sample first on a risky new behavior

Prove a new behavior on one real sample and read the result before fanning it out. A mocked-green suite is not that sample when the spec's proof is a live response.

---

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

## 9. Escalation

Escalate one item. Do not attach a list.

Do not escalate what the foundry can measure. Do not re-ask a decision already made. Search the spec and the prior verdicts before writing the packet. An ask that re-opens a settled row is noise, and noise trains the human to ignore the next real one.

Do not ask a human to click through a dashboard until you have shown you cannot do the step. If their action cannot produce the evidence you need, the ask is unsatisfiable. Close it and measure the branch that actually emits the evidence.

### The packet

```text
Decision: <one question. Reply "a" or "b".>
Context: <what it is, why it exists, what changes if they say yes.>
Recommendation: <one option.>
Why: <the trade-off.> Confidence: <N>% (<what that number rests on>).
Risk if you don't: <what happens, how soon, reversible or not.>
```

Facts in the packet were re-checked in this run. A remembered status is not allowed in the packet.

After they answer, act in that turn and confirm what changed in one line. Do not carry the item into the next status as still waiting.

A human-owned row stays human-owned. Put the proposed fix in the packet if you have one. Do not apply it while you wait.

---

## 10. Dashboard truth

The page is a measurement surface, not a mood board.

Show, per pull request:

- Stage.
- Head the stage bound to.
- The model that answered each step, and its family.
- Retry count out of 3.
- Repo checks: pass, fail, unknown, or skipped, with the run id when there is one.
- Code Check verdict, Behavior Check verdict, verifier tags, judge verdict.
- Links to the spec, the pull request, and the reports.

Lies the page must not tell:

- A missing judge rendered as ready.
- A requested model shown as the model that answered.
- An unread check rendered as green.
- A builder self-approval rendered as Code Check.
- A verdict bound to a commit that is not the current head, without saying the head moved.
- A reconstructed summary rendered as the reviewer's file.

If the review artifact can be rewritten while the review runs, pin the hash the reviewer actually tested. A later, greener file does not retire a finding against the old bytes, and it does not confirm one either. Re-anchor, then grade.

Copy a verdict to a durable place before the workspace is deleted. A summary you write after the fact is your verdict, not the reviewer's. Label reconstructions as reconstructions.

---

## 11. Gotchas that earned a permanent check

These stayed because competent models still miss them. Each one is a measurement, not a slogan.

1. **Frozen head.** Every verdict names the full commit it graded. Grade that commit, not the default branch, not the work tree someone else is editing, not an intermediate patch in a series.
2. **Served family.** The model that answered is recorded from the run, not the request. Same family as the builder escalates.
3. **No silent pass.** Missing verdict, timeout, empty approve, unread checks, and builder self-approval do not merge.
4. **Verify before fix.** A changes-requested list is unverified until a third family tags each row. Only confirmed rows are fixed.
5. **Negative control.** A new test must fail on the unpatched source for the intended assertion.
6. **Set-diff.** Regressions, pre-existing failures, and fixes are three sets. A single count hides a swap.
7. **Cite what you opened.** Re-read the line at the reviewed commit. Memory and docstrings do not count.
8. **Same pull request.** A retry amends. It does not open a twin.
9. **Hidden scenarios stay hidden.** A leaked scenario is burned.
10. **Judge is blind to builder reasoning.** The spec, the reports, and the checks are the whole input.
11. **High-blast unclear blocks.** Money, auth, data loss, privacy, security. No waiver by vibes.
12. **Loader identity.** Hash the file the test imported.
13. **Do not green the check by reverting the fix.** Update the guard or the assertion. Keep the defect closed.
14. **Human rows stay human.** A confirmed code smell does not authorize a business choice.
15. **Absent is not present-but-broken.** A catch-all that maps both to the same sentinel is the bug. Grade the four cells: absent, present and raising at import, present but old, present and raising at call.
16. **Remedy checked separately.** A real bug plus a bad patch is still a bad patch.
17. **Twin files are one artifact.** Client and server copies of one rule are reviewed and tested together.
18. **Widening is listed, not assumed safe.** Name every refusal that became an accept.
19. **Truncation is not invention.** Missing rows stay missing.
20. **A recurring miss becomes a check.** The second time, prose has already failed.

---

## 12. What a trivial change may skip

A typo, a docs-only line, or a one-line config change with no behavior change may skip the full reviewer-critic loop.

The skip is a decision, logged on the dashboard, with the reason. It is not the default. It does not skip the one rule: the head is named, the checks that apply were read, and nobody called it merged without a recorded verdict.

Ship-critical paths do not skip. If the change can take money, grant access, destroy data, or publish, run the full isolation, including Behavior Check's hidden negative case.

---

## 13. Output the next stage can trust

Every stage ends with a receipt, not a mood.

- What changed, or what was graded.
- The head.
- What was verified, with the command and the observed result.
- What is unknown.
- The single verdict line, or an explicit statement that no verdict was reached.
- The one next action: send back, re-review, escalate, or stop.

If a required receipt is missing, the stage did not finish. Do not report done.

---

## Source note

The isolation and disagreement rules follow the public adversarial-review protocol in Qiu & Gill, "Adversarial Review: Structured Disagreement for Grounded Agentic Code Review" (arXiv:2608.18167), Section 4.4: a reviewer and a critic, a frozen artifact, and a forced three-way critic verdict, because unconstrained agree/disagree collapses into false consensus.

The rest is general method: spec before code, measure before trust, third-party reproduction before fix, minimal reversible diffs, and lessons stored as checks. Nothing here depends on a private installation.
