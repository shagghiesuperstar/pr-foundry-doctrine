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

