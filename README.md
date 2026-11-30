# Orchestrate

Orchestrate is a skill for coordinated work with native subagents: separate agents that execute assigned tasks within the host.
The root coordinator owns the global plan, cross-team assignments and interfaces, final integration and acceptance, user communication, and shared memory.
Each implementer owns the assigned implementation plan, changes, evidence, review, and repairs.
The root can implement an assigned slice or assign it to a subagent.

Invoke Orchestrate to select an execution structure with clear ownership and evidence of completion.
Simple tasks can remain with the root, even when the skill is explicitly invoked.
Delegate only when the benefit justifies coordination cost or an explicit role requirement applies.

| Mode | Typical task | Ownership |
| --- | --- | --- |
| Direct | Small correction or focused investigation | The root completes the work |
| Mixed | Main task with a useful independent investigation | The root and executors own separate slices |
| Delegated | Substantial independent work or required context isolation | Executors complete assigned work |

Reassess the mode when scope or dependencies change.
Complexity alone does not require delegation when the work cannot split usefully.

## Starting an implementation

The root first shows the intended outcome, scope and observable acceptance criteria and asks for confirmation.
For a small edit, a single question can name the change and its check. Read-only investigation can start immediately.
Implementation and write-enabled assignments wait for the user's answer. If the user corrects the proposal, confirm the revised terms.
An instruction to proceed with a previously confirmed plan carries that agreement into implementation, resumption and delegation.
Reopen only a change that affects the agreed outcome, scope, material risk decision or acceptance. The root handles this exchange when both skills are active.

## Optional hierarchical teams

Delegated work can remain flat, with the root scheduling leaves directly.
Hierarchy is an optional topology within delegated work, not a fourth execution mode.
Use it only when a bounded component benefits from its own decomposition, scheduling, or integration.

The root may explicitly appoint a team lead when the host exposes and permits native child dispatch at the lead's depth.
The host's usable depth and capacity must cover descendants and required independent reviewers.
A root dispatch tool does not prove that children can dispatch.
If nesting is unsupported, disabled, or unknown, retain permitted flat or direct execution without weakening required roles.
Do not emulate unavailable nesting.

A team lead owns component-local coordination, records, integration, acceptance, and known descendant obligations.
A leaf executes assigned work without implicit coordination authority.
Each executor sends requests to its immediate parent, either the root or an appointed lead.
Cross-team and user decisions escalate to the root, which retains global ownership and final acceptance.
Only the root communicates with the user and updates shared project memory.

## Use with three-loop-workflow

Orchestrate schedules work. When available and applicable, three-loop-workflow guides each implementation through Plan, Build, and Close.
It defines implementation depth, verification, review, and repair stop conditions.
Without that skill, Orchestrate uses the project's implementation workflow and checks.

Execution mode and implementation depth are separate decisions.
Direct execution can require Standard or Deep implementation gates, including independent review.
Assign the same implementation workflow to parent-owned and delegated changes.

Pass the confirmed terms into each implementation brief. Identify the choices the executor owns, any open user decision, relevant project knowledge, interfaces, workspace ownership and the local plan path.
Specify the starting revision and verify required uncommitted inputs before dependent implementation.
Executors return artifact revisions, evidence, review state, and unresolved requests.
The immediate parent resolves local scheduling requests; the root owns cross-team decisions and final integrated acceptance.
Successful local checks alone do not establish that the combined result works.

```text
Use $orchestrate to schedule this change.
Use $three-loop-workflow for each implementation assignment.
Keep cross-team interface decisions with the root.
Verify the integrated result before completion.
```

## Why use it?

- **Clear ownership.** Each task has a responsible agent, defined outputs, and acceptance evidence.
- **Continuous execution.** Internal milestones do not require repeated user confirmation.
- **Controlled parallel work.** Writers use isolated resources or execute in sequence when resources conflict.
- **Evidence of completion.** Final acceptance covers the integrated result, required checks, and agent status.
- **Context continuity.** Repository records preserve essential state across context transitions.

The skill limits redundant checks while preserving required reviews, host permissions, and existing authorization boundaries.
It does not promise faster execution for every task.

## Work records

Short parent-only work can use a compact record. Durable work uses `.agent/<task-id>/` unless the project selects another location.
The root owns STATE.md for current conditions, TODO.md for unfinished work, and HANDOFF.md for the next recovery action.
Team leads scope the same records under their assigned component paths.
Implementation plans and detailed evidence stay with their task owners.

The [context continuity rules](orchestrate/references/context-continuity.md) define admission, replacement, exit, ownership, and selective reads.
New work does not load old task records. Recovery starts with the named handoff and follows only necessary references.
Closed tasks retain evidence receipts outside the active read route. Evidence retention does not require default context loading.

At entry, inspect the project memory selector and read only applicable details.
Memory contains sourced, reusable information absent from authoritative instructions and documentation.
Review what could change a future decision after a verified delivery, substantive feedback, or a repair that reveals something new.
Explicit lasting preferences apply within their stated scope. One-time requests stay with the task.
Correct superseded entries and remove stale pointers. When nothing qualifies, leave memory unchanged.
Only the root writes shared project memory. Leaves and team leads return sourced candidates through their immediate parent.
The root notifies affected active owners of the change they must make and checks the resulting output.
Future agents use matching entries at intake. A successor recovers the current agreement through the named handoff.

## Example requests

Explicitly invoke the skill with `$orchestrate`, or request multi-agent orchestration.
Include the deliverable, constraints, and expected checks.

```text
Use $orchestrate to implement CSV export in this repository.
Preserve the existing API and package manager.
Run the project checks and report the final result.
```

```text
Use $orchestrate to investigate this failing build.
Delegate independent investigations where useful.
Integrate the required fixes and run the project checks.
```

Ordinary tasks and requests to inspect or edit this skill do not activate its orchestration workflow.

## Requirements and boundaries

Delegated execution requires native subagent capabilities and permission to delegate.
If delegation is unavailable, the parent can execute directly when host and user instructions permit it.
If a required role is unavailable, report the blocker and actionable task briefs.
Preserve explicit user role assignments and required independent review in every mode.

The skill uses only exposed host capabilities.
It does not provide an agent runtime or bypass host permissions.
Hierarchy is optional and does not require every host to expose nested dispatch, descendant status, or cancellation controls.
Required reviews and checks take precedence over optional efficiency measures.

## Skill files

| File | Purpose |
| --- | --- |
| [SKILL.md](orchestrate/SKILL.md) | Activation rules, operating contract, and execution workflow |
| [Agent metadata](orchestrate/agents/openai.yaml) | Display name, short description, and default prompt |
| [Runtime capabilities](orchestrate/references/runtime-capabilities.md) | Delegation, resource isolation, and capacity |
| [Dispatch](orchestrate/references/dispatch.md) | Task slices, agent briefs, and result contracts |
| [Acceptance](orchestrate/references/acceptance.md) | Checks, reviews, and failure handling |
| [Context continuity](orchestrate/references/context-continuity.md) | State preservation and recovery after context transitions |

The skill loads references only when the next decision requires them.
The `metadata.version` field in [SKILL.md](orchestrate/SKILL.md) records the skill version.

## Version history

See [CHANGELOG.md](CHANGELOG.md) for dated changes and source commits.
When the skill version changes, update the changelog in the same change.
Keep entries in descending version order and describe changes that affect users.
If a version exists only during development, identify it without inventing a separate release.
Documentation-only edits do not require a skill version increase.
