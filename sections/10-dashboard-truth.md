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

