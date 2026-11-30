# Dispatch and result contracts

Use this reference when the selected mode includes delegated slices.
Do not create slices or agent briefs for direct execution.

For implementation, obtain the user confirmation required by SKILL.md before sending a write-enabled brief. Read-only investigation can proceed. Use the smallest useful dependency plan;
avoid creating slices solely to increase utilization. Resolve critical shared
interfaces before dependent implementation. Dispatch ready independent work;
wait only when the next decision needs an outstanding result.

Use fresh, self-contained briefs when supported and useful. Pass necessary
context explicitly instead of assuming inherited history. Require executors
to read applicable project instructions and relevant skills.

For implementation assignments, identify the implementation workflow and its entry point.
When applicable, direct the implementer to use `three-loop-workflow` for its assigned change.
Let the implementer choose depth and report required roles before dependent work starts.
Cite the latest confirmed outcome and acceptance. Distinguish decisions the user made, implementation choices delegated to this owner, and open user decisions.
An open decision blocks writes that depend on it. Inherit confirmed terms without asking the user again.
If another plausible interpretation changes the result, report the difference to the parent and pause affected implementation.

## Bounded teams

Apply SKILL.md's topology gate before assigning a team lead.
Give the lead one bounded component outcome, its immediate parent, and explicit child-dispatch authority.
Allow component-local decomposition, scheduling, integration, and acceptance only within that assignment.
Leaves request coordination or additional roles from their parent; they do not appoint themselves leads.

Keep cross-team interfaces, global scope, final acceptance, user communication, and shared memory with the root.
Route requests beyond the lead's authority through its parent to the root.
Use existing records under the assigned component path, not a separate team-record system.

## Brief template

- Task ID, objective, and reference to the confirmed terms for implementation:
- Expected deliverables:
- Role: leaf or explicitly appointed team lead; immediate parent and escalation route:
- Background and source paths:
- Dependencies and interface contracts:
- Workspace and owned files/resources:
- Required starting revision and uncommitted inputs, with verification before dependent implementation:
- Permitted operations, delegated choices, and decisions reserved for the user:
- Applicable instructions and skills, and the practical effect and source of each relevant project lesson:
- Implementation plan path and shared acceptance references:
- Acceptance criteria and focused checks:
- Required roles and capacity, with permitted review fallback:
- For team leads: bounded component outcome, permitted child roles and operations, usable depth/capacity constraints, and reserved reviewer capacity:
- Integration executor and local-versus-global acceptance ownership:
- Current task HANDOFF.md path and any assigned STATE.md or TODO.md sections, scoped to the owning coordinator:
- Separate executor evidence path and expected report format:
- Execution policy: batch related changes; continue through internal milestones;
  verify meaningful units, not individual edits; avoid repeated checks without
  a changed artifact, failure, or unresolved concern.
- Coordination boundary: do not recursively orchestrate unless assigned;
  report concise findings and evidence paths, not full transcripts.

## Result template

- Task ID; exposed agent ID; execution status:
- Produced or changed paths:
- Completed behavior or findings:
- Implementation depth, plan path, review state, repair round count, and local acceptance:
- Checks, artifact revision, outcomes, and evidence paths:
- For teams: integrated component result, child artifact/evidence references, exposed descendant IDs and supported status observations, and unresolved descendant obligations:
- Requests for scope, interface, workspace, roles, or user decisions:
- Sourced lessons affecting active or future assignments, if any:
- Remaining gaps, blockers, and required follow-up:
- Modifying commands still active or unknown, including known descendants:

Validate structured results; do not assume host schema enforcement.
Store verbose logs and intermediate evidence in task-local files when available.
Use one integration executor for each result; provide all changes, contracts, and checks.
The coordinator or a qualified executor may perform integration unless a governing workflow requires an independent owner.
Assign independent review separately. A team lead's local acceptance does not establish root integrated acceptance.

The immediate parent resolves executor requests within its authority.
Escalate cross-team and user decisions to the root.
Send affected owners the revised instruction and the output or check it changes. A file update alone does not notify a running agent. If the owner cannot be reached, keep its affected output pending verification against the revision.

Revise affected slices when evidence changes dependencies or assumptions.
Continue unaffected ready work. Cancel obsolete work through supported mechanisms.
Do not expand authorized scope or relax acceptance criteria to disguise failure.
