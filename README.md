# PR Foundry Engineering Doctrine

The engineering method behind the PR Foundry Grok Bot template: write the spec, split the work, build in parallel, run the repo's own checks, then two isolated reviews, then a judge who never sees the builder's reasoning.

Author: [@pixelrainbownft](https://x.com/pixelrainbownft)

## Root doctrine

This is a sister of [Commander's Intent](https://github.com/shagghiesuperstar/commanders-intent). Its `SECURITY.md` section 9 (cloud coding agents) is the floor. This doctrine adds the stricter foundry rules on top. See the Root doctrine part of [`sections/00-intro.md`](sections/00-intro.md).

## Canonical file

[`DOCTRINE.md`](DOCTRINE.md) is the canonical, complete text. The files in [`sections/`](sections/) are the same text split at each top-level `## ` heading so a bot can load one stage at a time. Concatenating them in order reproduces `DOCTRINE.md` byte for byte.

## Sections

| File | Heading |
|---|---|
| [`sections/00-intro.md`](sections/00-intro.md) | PR Foundry Engineering Doctrine; Root doctrine; The one rule; What this foundry is for; What does not belong in this template |
| [`sections/01-truth.md`](sections/01-truth.md) | 1. Truth |
| [`sections/02-spec-before-code.md`](sections/02-spec-before-code.md) | 2. Spec before code |
| [`sections/03-bitter-pill-bitter-lesson-compound-engineering.md`](sections/03-bitter-pill-bitter-lesson-compound-engineering.md) | 3. Bitter pill, bitter lesson, compound engineering |
| [`sections/04-build.md`](sections/04-build.md) | 4. Build |
| [`sections/05-repo-checks-run-first.md`](sections/05-repo-checks-run-first.md) | 5. Repo checks run first |
| [`sections/06-isolation.md`](sections/06-isolation.md) | 6. Isolation |
| [`sections/07-find-then-verify-then-fix.md`](sections/07-find-then-verify-then-fix.md) | 7. Find, then verify, then fix |
| [`sections/08-the-judge.md`](sections/08-the-judge.md) | 8. The judge |
| [`sections/09-escalation.md`](sections/09-escalation.md) | 9. Escalation |
| [`sections/10-dashboard-truth.md`](sections/10-dashboard-truth.md) | 10. Dashboard truth |
| [`sections/11-gotchas-that-earned-a-permanent-check.md`](sections/11-gotchas-that-earned-a-permanent-check.md) | 11. Gotchas that earned a permanent check |
| [`sections/12-what-a-trivial-change-may-skip.md`](sections/12-what-a-trivial-change-may-skip.md) | 12. What a trivial change may skip |
| [`sections/13-output-the-next-stage-can-trust.md`](sections/13-output-the-next-stage-can-trust.md) | 13. Output the next stage can trust |
| [`sections/14-source-note.md`](sections/14-source-note.md) | Source note |

## How a bot should load it

Load the section the stage needs, not the whole file. As the doctrine itself says: "Do not paste it whole into every agent. A bloated always-on prompt hides the rules that matter. Load the section the stage needs." Section 3 has a suggested split of sections across skills.

## Template

The link to the PR Foundry Grok Bot template will be added here later. When the template ships, add it to the template table in the Commander's Intent [`FABRIC.md`](https://github.com/shagghiesuperstar/commanders-intent/blob/main/FABRIC.md) in the same release.

## License

[MIT](LICENSE)
