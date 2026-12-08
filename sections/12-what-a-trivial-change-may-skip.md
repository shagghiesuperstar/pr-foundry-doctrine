## 12. What a trivial change may skip

A typo, a docs-only line, or a one-line config change with no behavior change may skip the full reviewer-critic loop.

The skip is a decision, logged on the dashboard, with the reason. It is not the default. It does not skip the one rule: the head is named, the checks that apply were read, and nobody called it merged without a recorded verdict.

Ship-critical paths do not skip. If the change can take money, grant access, destroy data, or publish, run the full isolation, including Behavior Check's hidden negative case.

---

