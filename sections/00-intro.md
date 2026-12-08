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

