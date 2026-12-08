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

