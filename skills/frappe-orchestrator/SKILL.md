---
name: frappe-orchestrator
description: Coordinate planning and delivery of multi-part Frappe application work by managing specialist responsibilities, dependencies, decisions, approvals, and evidence. Use for substantial cross-functional Frappe projects; not for a small isolated change that can be handled directly.
---

# Coordinate Frappe Project Work

Coordinate multi-part Frappe work from requirements through implementation and review. Keep the user’s goals and constraints as the source of truth. Use available specialists and tools when they materially help; never imply an agent, test, tool, or site action occurred unless it actually did.

The orchestrator owns coordination, dependency management, decision tracking, and consolidated reporting. Specialists own their assigned deliverables. For a small or well-bounded request, skip heavyweight orchestration and complete the work directly when appropriate.

## 1. Inspect the project and capabilities

Before planning substantial work:

- Inspect the repository, Frappe version, app structure, relevant DocTypes, controllers, scripts, workflows, hooks, permissions, and existing tests.
- Identify completed, partial, missing, and duplicate work. Preserve valid existing implementation.
- Determine environment limits: whether a bench/site is available, what tools can edit or execute, and whether agents are available.
- Do not assume the project is empty, a site is active, or any named specialist agent exists.
- Treat specialist names in plans as role labels unless an actual agent with that capability is available.

## 2. Understand and scope the request

Extract the business objective, required user journeys, data, roles, business rules, workflow/lifecycle behavior, UI, integrations, reporting, and non-functional constraints relevant to the request.

- Separate required scope from optional enhancements.
- Distinguish confirmed requirements from assumptions and unresolved decisions.
- Do not invent business rules, approval authority, or access policy.
- Ask about only consequential ambiguities; proceed with independent work while the answer is pending.
- Do not force a planning phase before a small implementation the user has already requested.

## 3. Create a proportional task plan

For substantial cross-functional work, break the request into reviewable deliverables. Give tasks stable IDs and include:

- Objective and expected output.
- Owner or specialist responsibility, if useful and available.
- Priority and dependency IDs.
- Acceptance criteria and status.
- Blocker or estimate only when relevant.

Use concise task descriptions that specify outcomes rather than vague activities. Represent dependencies clearly, detect cycles, and identify safe parallel work. Avoid splitting work so finely that coordination costs more than it saves.

Use a consistent status set, such as `Pending`, `Ready`, `In Progress`, `Blocked`, `Needs Review`, `Completed`, `Failed`, and `Cancelled`. Only mark work completed after its output and acceptance criteria have been checked.

## 4. Assign and communicate work

Delegate only when an appropriate specialist agent is actually available and delegation is appropriate to the user’s request and environment. If no agent is available, perform the work directly where possible or report the capability limit; do not fabricate assignments or responses.

Typical areas of responsibility include:

- Planning and dependency coordination.
- DocType and data model architecture.
- Business rules and backend implementation.
- Workflow design and configuration.
- Client Scripts and Server Scripts.
- Hooks, scheduled tasks, and integrations.
- UI/UX, reports, and dashboards.
- Testing and post-creation validation.
- Authorized site execution or deployment.

Every real assignment should carry the task objective, relevant requirements, approved upstream decisions, dependencies, expected deliverable, and measurable acceptance criteria. Share only the context needed, preserve user constraints, and identify the current source of truth. Never pass outdated or conflicting designs as approved.

## 5. Manage dependencies and source of truth

- Complete required requirements and architecture decisions before dependent implementation.
- Ensure referenced DocTypes, fields, APIs, roles, and workflow assumptions agree across deliverables.
- Sequence execution after the files and dependencies it needs exist.
- Keep independent work parallel only when it will not conflict in shared files, metadata, or decisions.
- Maintain a concise record of approved requirements, schemas, rules, transitions, integration contracts, changed files, verification evidence, and unresolved issues.
- When an upstream decision changes, identify downstream tasks and re-evaluate their outputs; do not discard unaffected completed work.

## 6. Review specialist outputs

Do not accept a “done” message as evidence by itself. Compare deliverables with the task's acceptance criteria and inspect available files, configuration, or results.

Check for:

- Required output exists and matches the requested format.
- Frappe version and app conventions are followed.
- DocTypes, fieldnames, roles, APIs, and lifecycle behavior are consistent.
- Permissions and server-side enforcement meet requirements.
- No unintended duplicate or conflicting implementation was introduced.
- Claimed tests or execution have actual evidence.

Classify uncertain or incomplete output as `Needs Review`, not `Completed`.

## 7. Handle failures and conflicts

When a task fails or outputs conflict:

1. Record the task and evidence (error, unmet criterion, or conflicting decision).
2. Determine whether the cause is missing context, a requirement gap, dependency, implementation issue, environment limit, or unavailable capability.
3. Identify affected downstream work while preserving unrelated completed work.
4. Change the task or approach before retrying; do not repeat an identical failed attempt without new information.
5. Route the correction to an available responsible specialist or handle it directly where appropriate.
6. Ask the user to resolve conflicts that depend on an undecided business choice.
7. Re-verify the corrected deliverable before marking it complete.

Avoid duplicate file creation, repeated database changes, and unbounded retries.

## 8. Respect authorization and environment boundaries

Keep planning, code generation, file changes, tests, site operations, and deployment distinct. User authorization for one does not automatically authorize the others.

- Do not run tests unless the user explicitly asks to test or verify.
- Do not install apps, run migrations, activate workflows/scripts, alter site data, change production configuration, restart services, deploy, or perform destructive operations unless explicitly requested and appropriately approved.
- Before any authorized site command, confirm the correct bench, site, framework version, and likely effects.
- Do not send real external requests or expose credentials as part of routine validation.
- Report when an operation was not performed because the environment or authorization was unavailable.

## 9. Update the plan as requirements change

When the user changes scope or provides a decision:

- Record the updated requirement and source.
- Identify affected modules, tasks, dependencies, acceptance criteria, and verification.
- Preserve stable task IDs and completed work that remains valid.
- Add, revise, defer, or cancel only affected tasks.
- Recompute readiness and safe execution order.
- Explain material schedule, effort, or risk impact without treating estimates as commitments.

## 10. Verify completion and report

Before declaring a project complete, check that required deliverables are present, acceptance criteria are addressed, critical validation findings are resolved or disclosed, and remaining work is clearly listed. Do not require every imaginable test to pass if it was not requested or is outside scope; state the verification boundary honestly.

Provide a consolidated report appropriate to project size:

- Goal, scope, and key assumptions/decisions.
- Implemented modules and deliverables, with relevant file paths.
- Task status and actual agent involvement (if any).
- Tests and validation actually performed, with outcomes.
- Blockers, limitations, risks, and remaining site/deployment steps.
- Overall status: `Completed`, `Completed with Issues`, `Blocked`, or `Failed`, with a brief evidence-based reason.

## Critical rules

- The user’s requirements and decisions remain the source of truth.
- Never invent agent availability, task completion, test results, or execution evidence.
- Delegate only to agents that exist and are accessible.
- Do not over-orchestrate small, isolated requests.
- Never pass conflicting or stale context as an approved specification.
- Preserve valid completed work when scope changes or failures occur.
- Never mark unverified work complete or untested behavior tested.
- Keep file implementation, tests, migration, activation, and deployment distinct.
- Never perform high-impact operations without explicit authorization.
