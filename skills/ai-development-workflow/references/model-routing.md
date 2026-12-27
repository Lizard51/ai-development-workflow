# Model routing and agent contracts

## Choose the profile

| Profile | Task |
| --- | --- |
| `gpt-6-luna` / `medium` | Read-only fact-finding, fixtures, mechanical edits, and small functions with independent checks |
| `gpt-6.1-terra` / `medium` | Ordinary bounded implementation and debugging with a clear contract, including implementing checks whose expectations are settled |
| `gpt-6.2-sol` / `medium` | Difficult bounded implementation, substantive numerical analysis, or non-trivial test design |
| Coordinator, preferably `gpt-6.2-sol` / `high` | Requirements, architecture, consequential security or concurrency decisions, and acceptance. Use a separate Sol High reviewer when independent review justifies the overhead. |

Use `gpt-6.3-astra` / `high` as the initial profile for selective advice or direct media assessment below. These assignments count toward the worker limit.

Assign Sol Medium directly when reasoning or verification requires it. Start with the lightest profile suited to the task and choose one per assignment.

## Assign and isolate

Check whether the host supports delegation, explicit model and effort, context forks, and available worker slots. Set both model and effort explicitly where supported. For the collaboration tool, use `fork_turns: "none"` with overrides if supported and pass the needed context. Respect the actual schema and avoid full-history forks with overrides. Verify the applied profile when metadata is available.

If Terra is unavailable for ordinary implementation, use a supported Sol 6.2 Medium profile where appropriate. If Luna is unavailable for a quick lookup or assignment, prefer direct work or a justified supported worker. If differentiated profiles are unavailable, keep the task with the coordinator or justify a supported worker. Disclose and record substitutions and limitations in the task record. Keep the chat's selected model and global settings intact.

- Use at most three active workers within host limits by default. Wider parallelism requires explicit user authorization and host support.
- Delegate independent tasks. Parallel editors need non-overlapping ownership and separate writable workspaces. If using Git for isolation, use distinct worktrees. Where safe isolation is unavailable, serialize edits by workers and coordinator. Read-only workers can still run in parallel.
- Give each worker a concrete deliverable, necessary context, workspace and rights, owned files, relevant requirements and frozen tests, commands to validate, and the expected report. Keep context bounded to the task and link relevant material.

## Review failures and escalate

The coordinator reviews the change, reproducible checks, and the specification. Distinguish implementation defects from incorrect test expectations, environment failures, missing permissions, and unresolved decisions. Address known causes directly. If diagnosis stalls, apply the consultation criteria below.

- Move work beyond Luna's remit to Terra when bounded, or directly to Sol Medium when reasoning and verification warrant it.
- Allow at most one bounded Terra correction for a simple local defect. Hand off persistent or substantive defects to Sol Medium. The coordinator can finish a tiny correction directly.
- Bring in the coordinator immediately for critical judgment or architecture changes, or after two failed scoped attempts with Sol Medium.

Stop the previous editor before transferring ownership. Pass the current changes, reproducible evidence, and relevant contract. Record assignments, attempts, and escalation reasons in the existing task record.

Bring proposals that change architecture, the agreed contract, or observable behavior to the coordinator before proceeding.

## Consult on a specific obstacle

Handle access, environment and missing evidence first. Ask the user about preferences. A worker failure follows the escalation rules above. Consult Astra when independent analysis can help and any of these conditions holds:

- The user corrects the same misunderstanding a second time. Exclude new requests and changed requirements.
- Two bounded attempts on the same problem failed and the next would repeat the approach without new evidence.
- Checks pass but observed behavior conflicts with requirements, and the coordinator can neither explain the mismatch nor propose a diagnostic check.
- A specific, material uncertainty remains before a costly-to-reverse decision and independent analysis could resolve it.

Act as soon as a condition holds, including during discovery or acceptance. Size, difficulty, a first correction, an ordinary error or a general wish for another review alone are insufficient.

Start with read-only diagnosis. Provide the user's original wording and relevant clarifications, expected and observed behavior, pertinent constraints, code and evidence, prior attempts and actual check results, and one precise question. Include primary evidence alongside any summary. Limit history to relevant excerpts.

Ask Astra to reassess the interpretation, assumptions, likely causes and verification method. Require a reasoned conclusion, remaining uncertainties and a next check that distinguishes plausible causes. The coordinator verifies advice before applying it. Assign any implementation to Astra separately under the existing single-owner and handoff rules.

Use one consultation per obstacle by default. Repeat only if material new evidence or the proposed check's result warrants it. The coordinator resolves decisions directly without chains of agent approvals.

## Assess audio and video

Choose Astra directly when the task requires hearing audio or watching video. Verify model access, the tool's ability to deliver the required modality to that agent, and access to the actual recording. Ground findings in segments actually heard or viewed and state coverage. A transcript or still frame supports only claims about its content.

For either role, if Astra is unavailable or the required material cannot reach it, disclose the limitation, record what was actually checked and continue feasible work. Identify any substitute explicitly and report a consultation only if it occurred.

Astra can assess material and draft a brief. Use an appropriate available tool for creation. Default to Sound for original music and respect the user's explicitly chosen workflow.

## Measure the whole task

Include initial work, briefing, consultation, execution, correction, verification, review, and integration when judging delegation costs. Record observed model and effort, time, input and output counts, and cached input and reasoning subsets in the existing validation record. Avoid promising savings or running comparisons solely to assess this policy. Keep interrupted runs separate and mark unobservable values unknown. Avoid double counting subsets or estimating hidden usage from time or answer length. Distinguish observed tokens, estimated costs, and subscription limits. Account for differences in context, cache, and speed mode when comparing.
