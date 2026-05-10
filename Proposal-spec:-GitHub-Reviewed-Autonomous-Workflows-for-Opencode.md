## 1. Summary

This proposal adds a workflow system to opencode that lets users delegate planning, implementation, review response, validation, and session management while keeping GitHub as the approval surface.

The feature introduces a structured workflow lifecycle. Opencode first creates reviewable planning artifacts and submits them to GitHub as a plan pull request. Only after that plan pull request is approved can opencode execute code changes. Implementation work is submitted as a separate code change pull request. Both pull requests are tracked for comments, review decisions, requested changes, and approval evidence.

The proposal is designed to make autonomous work safer, more auditable, and easier to supervise. It separates planning approval from code approval, records decisions, preserves workflow state across restarts, and exposes every related session in both the command line interface and the terminal interface.

## 2. Problem statement

Opencode can help users plan and implement changes, but autonomous work needs stronger boundaries when the work spans multiple steps, reviews, and source control updates.

The current gap is not only execution. The missing product capability is an auditable workflow loop that can:

1. Produce a reviewable plan before implementation starts.
2. Require explicit approval before editing product code.
3. Track GitHub review feedback and route it to the right session.
4. Prevent scope expansion without a new approval step.
5. Show every agent session involved in a workflow.
6. Resume safely after process restarts.
7. Separate planning approval from implementation approval.

Without these controls, an autonomous workflow can drift from the approved intent, lose review context, or hide which session performed which action.

## 3. Goals

1. Add a workflow command family to opencode.
2. Generate durable workflow artifacts before code changes begin.
3. Submit planning artifacts to GitHub as a plan pull request.
4. Track GitHub issue comments, review comments, review states, and requested changes.
5. Revise plan artifacts until the plan pull request is approved.
6. Treat the approved plan pull request head as the approved spec source.
7. Start implementation only after plan approval.
8. Submit implementation as a separate code change pull request.
9. Track code review comments and requested changes until code approval.
10. Pause when feedback or steering expands scope.
11. Persist workflow state across process restarts.
12. Make every workflow session visible and inspectable.
13. Let users steer active workflow sessions without bypassing approval gates.

## 4. Non goals

1. GitHub Actions are not required.
2. The plan approval pull request and code approval pull request are not combined.
3. Product source files are not edited during planning.
4. Scope is not silently expanded after approval.
5. Steering instructions cannot bypass the approved spec.
6. Normal opencode sessions are not replaced.
7. Pull requests are not automatically merged unless a later policy explicitly adds that ability.

## 5. Proposed solution

Add a workflow coordination layer on top of existing opencode sessions.

A user starts a workflow from the command line interface or terminal interface. Opencode creates a workflow identifier, stores workflow artifacts under a project visible workflow directory, starts a planner session, and writes the initial spec, tasks, impact contract, GitHub state, workflow state, and decision log.

After artifact validation passes, opencode creates a plan branch and submits a plan pull request to GitHub. The plan pull request contains only workflow artifacts and review context. Opencode then monitors the plan pull request for comments and review decisions. When reviewers request changes, opencode creates or resumes a plan reviewer session, updates the planning artifacts, pushes a revision, replies with evidence, and records the decision.

When GitHub shows the plan pull request is approved, opencode records the approved spec hash, head commit, approval evidence, and approved scope summary. The executor session can then begin implementation from that approved plan.

Implementation happens in bounded steps. The executor reads the approved spec, selects tasks, checks scope, edits allowed files, runs validations, updates task evidence, and detects drift. When work is ready, opencode creates a separate code change pull request. Code review feedback is synchronized and handled through the same scope guarded loop.

The workflow completes only after the code change pull request is approved and all required workflow validations have passed.

## 6. Primary users

1. Engineers who want opencode to perform multi step repository work with review gates.
2. Reviewers who need a clear plan before code changes start.
3. Maintainers who want auditable evidence for autonomous changes.
4. Users who want to inspect and steer the agent sessions involved in a workflow.

## 7. User experience

### 7.1 Start a workflow

Example:

```text
opencode workflow start "Add password reset flow"
```

Expected behavior:

1. Opencode creates a workflow identifier.
2. Opencode creates the workflow artifact directory.
3. Opencode starts a planner session.
4. Opencode writes required planning artifacts.
5. Opencode validates that no product source files changed during planning.
6. Opencode creates or selects a plan branch.
7. Opencode submits a plan pull request unless the user chooses local draft mode.
8. The workflow moves to awaiting plan review.

### 7.2 Review the current workflow status

Example:

```text
opencode workflow status wf_123
```

The status view shows:

1. Workflow state.
2. Plan pull request link and review state.
3. Code change pull request link and review state when available.
4. Approved spec version.
5. Approved plan commit.
6. Current task.
7. Active session.
8. Latest validation result.
9. Changed files.
10. Open GitHub comments that still need action.
11. Whether user input is needed.

### 7.3 Submit the plan pull request

Example:

```text
opencode workflow submit plan wf_123
```

Expected behavior:

1. Required artifacts are validated.
2. The branch is confirmed to contain only allowed planning artifacts.
3. The plan branch is pushed.
4. A plan pull request is created or updated.
5. The pull request body includes the spec summary, task summary, impact summary, and workflow links.
6. Pull request number, link, branch, head commit, and review state are stored.
7. The workflow moves to awaiting plan review.

### 7.4 Synchronize GitHub review state

Example:

```text
opencode workflow sync github wf_123
```

Expected behavior:

1. Fetch plan pull request state.
2. Fetch code change pull request state when available.
3. Fetch issue comments, review comments, review decisions, and requested changes.
4. Mark comments as open, addressed, out of scope, superseded, or blocked.
5. Create response tasks for actionable comments.
6. Record GitHub review events in the decision log.
7. Advance workflow state when approval gates are satisfied.

### 7.5 Revise the plan

Example:

```text
opencode workflow revise plan wf_123
```

Expected behavior:

1. Read open plan pull request comments.
2. Create or resume a plan reviewer session.
3. Update planning artifacts.
4. Push updates to the plan branch.
5. Reply to GitHub comments with evidence.
6. Keep the workflow in awaiting plan review until approval is present.

### 7.6 Run implementation

Example:

```text
opencode workflow run wf_123
```

Expected behavior:

1. Refuse execution when the plan pull request is not approved.
2. Validate that the local approved spec hash matches the approved plan pull request head.
3. Create or resume an executor session.
4. Load the approved spec and task list.
5. Run the bounded autonomous execution loop.
6. Create or update the code change branch.

### 7.7 Submit implementation for review

Example:

```text
opencode workflow submit code wf_123
```

Expected behavior:

1. Confirm that execution is based on an approved plan pull request.
2. Confirm that code changes remain inside the impact contract.
3. Push the code change branch.
4. Create or update the code change pull request.
5. Include approved plan evidence, validation evidence, and task completion summary.
6. Store pull request number, link, branch, head commit, and review state.
7. Move the workflow to awaiting code review.

### 7.8 View workflow sessions

Example:

```text
opencode workflow sessions wf_123
```

Example output:

```text
Planner          ses_001   complete   Generated SPEC.md and opened plan pull request
Plan reviewer    ses_002   active     Addressing GitHub plan comments
Executor         ses_003   active     Editing src/auth/reset.ts
Validator        ses_004   waiting    Typecheck failed
Code reviewer    ses_005   waiting    Awaiting GitHub review comments
Amendment        ses_006   paused     Needs approval
```

### 7.9 Open a workflow session

Example:

```text
opencode workflow session wf_123 ses_003
```

Expected behavior:

1. Open the normal opencode session transcript.
2. Add workflow context at the top.
3. Show approved spec version, current task, session role, plan pull request link, and code change pull request link when available.

### 7.10 Steer a session

Example:

```text
opencode workflow steer wf_123 ses_003 "Pause after the next edit and show the diff"
```

Expected behavior:

1. Append the instruction to the target session.
2. Record the instruction in the decision log.
3. Recheck approved scope before acting.
4. Pause and request amendment if the instruction expands scope.
5. Explain scope related refusals in the relevant GitHub response when applicable.

## 8. Terminal interface proposal

Add a workflow area to the terminal interface with these views:

1. Workflows.
2. Spec.
3. Tasks.
4. Impact.
5. GitHub.
6. Sessions.
7. Changes.
8. Decisions.
9. Amendments.

### 8.1 Workflow list

The workflow list shows:

1. Workflow title.
2. Status.
3. Current phase.
4. Plan pull request review state.
5. Code change pull request review state.
6. Active session.
7. Last activity.
8. Whether input is needed.

### 8.2 Workflow detail

The workflow detail view shows:

1. Summary.
2. Status.
3. Approved spec version.
4. Approved plan commit.
5. Plan pull request link.
6. Code change pull request link when available.
7. Current task.
8. Active session.
9. Validation result.
10. Scope status.
11. Open GitHub comments.
12. Available actions.

### 8.3 GitHub view

The GitHub view shows the review state for both pull requests.

Fields:

1. Pull request type.
2. Pull request number.
3. Pull request link.
4. Branch.
5. Head commit.
6. Review decision.
7. Required reviewers.
8. Latest review time.
9. Open issue comments.
10. Open review comments.
11. Comment status.

Selecting a comment opens the related opencode session context and the proposed response.

### 8.4 Sessions view

The Sessions view shows all sessions that belong to the workflow.

Fields:

1. Session role.
2. Session identifier.
3. Agent name.
4. Status.
5. Started time.
6. Last activity.
7. Current task.
8. Files touched.
9. Related GitHub comment when applicable.
10. Whether input is needed.

When the user selects a session, opencode opens the session transcript with workflow context.

## 9. Workflow artifacts

All project visible workflow artifacts live under:

```text
.opencode/workflows/wf_123
```

Required files:

```text
SPEC.md
TASKS.md
IMPACT.md
GITHUB.md
STATE.json
DECISIONS.md
AMENDMENT.md
```

`AMENDMENT.md` is created only when needed.

### 9.1 SPEC.md

Required sections:

1. Summary.
2. Goals.
3. Non goals.
4. Current behavior.
5. Proposed behavior.
6. Architecture.
7. Files expected to change.
8. Data model changes.
9. Command line changes.
10. Terminal interface changes.
11. GitHub pull request flow.
12. Test plan.
13. Rollback plan.
14. Open questions.

### 9.2 TASKS.md

The task list must be deterministic and executable.

Each task includes:

1. Stable task identifier.
2. Description.
3. Expected files.
4. Validation command when applicable.
5. Status.
6. Evidence after completion.
7. Related GitHub comment when the task addresses review feedback.

### 9.3 IMPACT.md

The impact contract defines what the executor is allowed to touch.

Required sections:

1. Allowed file changes.
2. Expected new files.
3. Forbidden paths.
4. Dependency changes.
5. Data model changes.
6. Security considerations.
7. Migration risk.
8. User visible changes.
9. GitHub review response boundaries.
10. Rollback notes.

### 9.4 GITHUB.md

`GITHUB.md` records human readable pull request and review state.

Required sections:

1. Plan pull request.
2. Plan review state.
3. Plan open comments.
4. Plan addressed comments.
5. Approved plan evidence.
6. Code change pull request.
7. Code review state.
8. Code open comments.
9. Code addressed comments.
10. Out of scope comments.
11. Review response log.

### 9.5 STATE.json

`STATE.json` stores machine readable workflow state.

It includes:

1. Workflow identifier.
2. Title.
3. Current status.
4. Original user request.
5. Spec version.
6. Approved spec hash.
7. Approved plan commit.
8. Plan pull request metadata.
9. Code change pull request metadata.
10. Current task identifier.
11. Open GitHub comments.
12. Session records.

### 9.6 DECISIONS.md

The decision log records major events.

Each entry includes:

1. Time.
2. Workflow identifier.
3. Session identifier when applicable.
4. Actor.
5. Event type.
6. Previous state.
7. New state.
8. Reason.
9. Evidence or artifact link.
10. GitHub pull request number when applicable.
11. GitHub comment link when applicable.

## 10. Workflow state machine

Required states:

```text
created
drafting_spec
submitting_plan_pull_request
awaiting_plan_review
addressing_plan_comments
plan_approved
executing
validating
submitting_code_pull_request
awaiting_code_review
addressing_code_comments
needs_amendment
paused
completed
failed
cancelled
```

Required transition principles:

1. Planning begins in created and moves to drafting spec.
2. Completed artifacts move the workflow to plan pull request submission.
3. A submitted plan pull request moves the workflow to awaiting plan review.
4. Plan comments move the workflow to addressing plan comments.
5. Addressed plan comments return the workflow to awaiting plan review.
6. Plan approval moves the workflow to plan approved.
7. Execution can begin only from plan approved.
8. Task edits move through executing and validating.
9. Completed and validated tasks move to code pull request submission.
10. A submitted code change pull request moves the workflow to awaiting code review.
11. Code review feedback moves the workflow to addressing code comments.
12. In scope review changes return to validation.
13. Scope drift moves the workflow to needs amendment.
14. User pause moves any active state to paused.
15. Unrecoverable errors move the workflow to failed.
16. User cancellation moves any non terminal state to cancelled.
17. Code approval and passing validation move the workflow to completed.

## 11. Agent roles

### 11.1 Planner session

Allowed:

1. Read files.
2. Search files.
3. Inspect repository structure.
4. Write workflow artifacts only.
5. Ask questions.
6. Prepare the plan pull request body.

Denied:

1. Edit product source files.
2. Run destructive commands.
3. Install dependencies.
4. Commit product code changes.

### 11.2 Plan reviewer session

Allowed:

1. Read GitHub comments on the plan pull request.
2. Group comments by required artifact change.
3. Update workflow artifacts.
4. Push plan branch updates.
5. Reply to GitHub comments with evidence.
6. Record comment handling.

Denied:

1. Edit product source files.
2. Treat plan approval as granted without GitHub approval evidence.
3. Ignore requested changes without a recorded reason.

### 11.3 Executor session

Allowed only after plan pull request approval:

1. Edit files allowed by the impact contract.
2. Run approved checks.
3. Update task status.
4. Write decision log entries.
5. Request amendments.
6. Prepare the code change pull request body.

Denied:

1. Change files outside approved scope.
2. Add dependencies not listed in the impact contract.
3. Continue after a failed scope guard.
4. Mark tasks complete without evidence.
5. Start implementation before plan approval.

### 11.4 Validator session

Allowed:

1. Run configured validation commands.
2. Summarize failures.
3. Link failures to tasks and GitHub comments.
4. Recommend retry, pause, or amendment.

Denied:

1. Modify source files unless explicitly promoted to executor role.

### 11.5 Code reviewer session

Allowed:

1. Read GitHub comments on the code change pull request.
2. Create response tasks for comments inside approved scope.
3. Route in scope code feedback to the executor.
4. Route scope expanding feedback to amendment.
5. Reply to GitHub comments after changes are pushed.
6. Record comment handling.

Denied:

1. Apply scope expanding feedback without amendment approval.
2. Mark comments addressed without evidence, explanation, or out of scope rationale.

### 11.6 Amendment session

Allowed:

1. Write `AMENDMENT.md`.
2. Explain why scope changed.
3. List additional files or tasks.
4. Link the GitHub comment that caused the amendment when applicable.
5. Wait for approval.

Denied:

1. Continue execution before amendment approval.

## 12. Autonomous execution loop

The executor loop runs only after plan approval.

Loop steps:

1. Load approved spec.
2. Load approved plan pull request metadata.
3. Load task list.
4. Choose next incomplete task.
5. Read relevant files.
6. Prepare local edit plan.
7. Check scope.
8. Apply edit.
9. Run targeted validation.
10. Summarize result.
11. Update task status.
12. Detect drift.
13. Continue, pause, amend, fail, submit code, or complete.

Stop conditions:

1. Plan pull request has unresolved requested changes.
2. Code change pull request has unresolved requested changes.
3. All tasks are complete and code change pull request is approved.
4. Maximum step count is reached.
5. Validation fails repeatedly.
6. User pauses the workflow.
7. Scope drift is detected.
8. User input is needed.
9. Permission is denied.
10. An unrecoverable error occurs.

## 13. Scope guard

The scope guard runs before edits, after edits, during review comment evaluation, and during steering.

Rules:

1. If a file is listed in the impact contract, allow the edit.
2. If a new file is under an allowed directory and new files are allowed, allow the edit.
3. If a dependency file changes without approval, pause and request amendment.
4. If a forbidden path is touched, fail or pause based on severity.
5. If an unknown path is touched, write `AMENDMENT.md` and pause.
6. If a GitHub comment requests work outside the approved spec, mark it as requiring amendment and pause before applying it.
7. If a GitHub comment requests a valid clarification or test inside scope, create a response task and continue.
8. Apply the same rules to steering instructions.

## 14. Approval model

### 14.1 Plan approval

Execution cannot begin until GitHub shows that the plan pull request is approved.

Plan approval records:

1. Workflow identifier.
2. Plan pull request number.
3. Plan pull request link.
4. Spec version.
5. Spec hash.
6. Head commit.
7. Approver.
8. Approval time.
9. Summary of approved scope.
10. Review evidence from GitHub.

When `SPEC.md`, `TASKS.md`, or `IMPACT.md` changes after approval, the approved hash no longer matches. The workflow must return to plan review or amendment approval.

### 14.2 Code approval

The workflow is complete only after the code change pull request is approved and validation requirements have passed.

Code approval records:

1. Workflow identifier.
2. Code change pull request number.
3. Code change pull request link.
4. Approved plan pull request number.
5. Approved spec hash.
6. Code head commit.
7. Validation evidence.
8. Approver.
9. Approval time.
10. Review evidence from GitHub.

## 15. Configuration

Project configuration can live in `opencode.json`.

Example:

```json
{
  "workflow": {
    "enabled": true,
    "max_steps": 50,
    "require_plan_pull_request_approval": true,
    "require_code_pull_request_approval": true,
    "allow_auto_amendment": false,
    "checks": ["test", "typecheck"],
    "allowed_paths": ["src", "packages", "docs"],
    "forbidden_paths": [".env", "secrets", "private"],
    "github": {
      "enabled": true,
      "remote": "origin",
      "plan_branch_prefix": "opencode/plan",
      "code_branch_prefix": "opencode/code",
      "plan_pull_request_base": "main",
      "code_pull_request_base": "main",
      "approval_source": "review_approval",
      "comment_sync_interval_seconds": 60
    }
  }
}
```

Configuration behavior:

1. `enabled` turns the workflow feature on or off.
2. `max_steps` bounds autonomous execution.
3. `require_plan_pull_request_approval` prevents implementation before plan approval.
4. `require_code_pull_request_approval` prevents completion before code approval.
5. `allow_auto_amendment` controls whether opencode can draft amendments automatically.
6. `checks` defines validation commands.
7. `allowed_paths` gives default workflow scope.
8. `forbidden_paths` blocks sensitive locations.
9. `github.enabled` turns GitHub submission and review tracking on or off.
10. `github.approval_source` defines whether approval comes from review approval, labels, or repository rules.

## 16. Service design

Add workflow services:

```text
packages/opencode/src/workflow/workflow.ts
packages/opencode/src/workflow/state.ts
packages/opencode/src/workflow/artifact.ts
packages/opencode/src/workflow/scope.ts
packages/opencode/src/workflow/approval.ts
packages/opencode/src/workflow/executor.ts
packages/opencode/src/workflow/session.ts
packages/opencode/src/workflow/events.ts
packages/opencode/src/workflow/github.ts
packages/opencode/src/workflow/review.ts
```

Service responsibilities:

1. Workflow service manages lifecycle.
2. State service loads and saves `STATE.json`.
3. Artifact service validates and writes workflow files.
4. Scope service enforces the impact contract.
5. Approval service manages hashes, approvals, and approval evidence.
6. Executor service runs the autonomous loop.
7. Session service links opencode sessions to workflow roles.
8. Event service emits workflow and session events.
9. GitHub service creates pull requests, fetches review state, fetches comments, posts replies, and records links.
10. Review service classifies comments and tracks comment status.

## 17. Server routes

Add server routes:

```text
GET    /workflow
POST   /workflow
GET    /workflow/:id
POST   /workflow/:id/submit-plan
POST   /workflow/:id/sync-github
POST   /workflow/:id/revise-plan
POST   /workflow/:id/run
POST   /workflow/:id/submit-code
POST   /workflow/:id/pause
POST   /workflow/:id/resume
GET    /workflow/:id/sessions
GET    /workflow/:id/sessions/:session_id
POST   /workflow/:id/sessions/:session_id/steer
POST   /workflow/:id/amendment/approve
```

## 18. Events

Workflow events:

```text
workflow.created
workflow.updated
workflow.plan_pull_request.submitted
workflow.plan_review.comment_received
workflow.plan_review.comment_addressed
workflow.plan_review.approved
workflow.execution.started
workflow.execution.paused
workflow.code_pull_request.submitted
workflow.code_review.comment_received
workflow.code_review.comment_addressed
workflow.code_review.approved
workflow.amendment.required
workflow.completed
workflow.failed
```

Session events:

```text
workflow.session.created
workflow.session.updated
workflow.session.paused
workflow.session.resumed
workflow.session.steered
workflow.session.completed
workflow.session.failed
```

The terminal interface subscribes to these events and updates live.

## 19. Permissions

Add workflow permissions:

```text
workflow.submit_plan_pull_request
workflow.sync_github
workflow.address_plan_review
workflow.execute
workflow.submit_code_pull_request
workflow.address_code_review
workflow.amend
workflow.steer
workflow.commit
workflow.branch
```

Permission prompts should be explicit and action oriented.

Examples:

```text
Submit this plan to GitHub as a plan pull request?
Address GitHub plan comment 1001 by updating SPEC.md?
Start code changes from the approved plan pull request?
Submit this implementation to GitHub as a code change pull request?
Approve amendment that adds package.json to scope?
Send this steering instruction to executor session ses_003?
```

## 20. Testing plan

### 20.1 Unit tests

1. State transitions.
2. Artifact parsing.
3. Spec validation.
4. Task list validation.
5. Impact contract parsing.
6. GitHub state parsing.
7. GitHub comment classification.
8. Scope guard path matching.
9. Approval hash behavior.
10. Plan pull request approval evidence.
11. Code change pull request approval evidence.
12. Session role mapping.
13. Steering event logging.

### 20.2 Integration tests

1. Start workflow and generate artifacts.
2. Submit plan pull request with only workflow artifacts.
3. Sync GitHub comments from the plan pull request.
4. Address plan comments and push updated artifacts.
5. Refuse execution before plan approval.
6. Record approved spec hash from approved plan pull request head.
7. Run approved workflow to completion.
8. Submit code change pull request with approved plan evidence.
9. Sync GitHub comments from the code change pull request.
10. Address code review comments that remain inside scope.
11. Pause and create amendment when a code review comment expands scope.
12. Approve amendment and resume execution.
13. Mark workflow complete only after code approval.
14. Pause and resume after process restart.
15. List workflow sessions from command line.
16. Open workflow session from terminal interface.
17. Steer active session and record decision.
18. Confirm steering cannot expand scope without amendment.

### 20.3 Terminal interface tests

1. Workflow list renders expected states.
2. Workflow detail shows active session.
3. GitHub view shows plan and code change pull request state.
4. GitHub view shows open and addressed comments.
5. Sessions tab shows all linked sessions.
6. Selecting a session opens the transcript with workflow context.
7. Plan review state updates when GitHub approval arrives.
8. Code review state updates when GitHub approval arrives.
9. Steering action writes a decision log event.
10. Amendment review blocks execution until approval.

## 21. Implementation plan

### Phase 1: Workflow state and artifacts

Deliver:

1. Workflow directory creation.
2. `STATE.json`.
3. `SPEC.md`.
4. `TASKS.md`.
5. `IMPACT.md`.
6. `GITHUB.md`.
7. `DECISIONS.md`.
8. Basic state machine.
9. Command line commands for start, status, and sessions.

Acceptance:

1. A workflow can be started.
2. Required artifacts are created.
3. The workflow can enter drafting spec.
4. GitHub fields are recorded even before pull requests exist.

### Phase 2: Plan pull request submission

Deliver:

1. Plan branch creation.
2. Plan pull request creation.
3. Plan pull request body generation.
4. Plan pull request state persistence.
5. Validation that plan pull requests include workflow artifacts only.

Acceptance:

1. The workflow can submit a plan pull request.
2. The pull request links to the required planning artifacts.
3. The workflow stores pull request number, link, branch, and head commit.
4. Product source files are not changed during planning.

### Phase 3: GitHub plan comment tracking

Deliver:

1. GitHub comment sync.
2. Review comment sync.
3. Review decision sync.
4. Plan reviewer session creation.
5. Plan comment response tasks.
6. Comment status tracking.

Acceptance:

1. The workflow sees plan pull request comments.
2. The workflow updates plan artifacts to address comments.
3. The workflow replies to comments with evidence.
4. The workflow waits until plan approval is present.

### Phase 4: Plan approval gate

Deliver:

1. Plan approval detection.
2. Approved spec hash.
3. Approved plan commit.
4. Approval evidence record.
5. Execution gate.

Acceptance:

1. The workflow refuses implementation before plan approval.
2. The workflow records approved plan state.
3. The workflow starts execution only from the approved spec.

### Phase 5: Executor loop

Deliver:

1. Executor session creation.
2. Task selection.
3. Scope guard.
4. Edit and validate loop.
5. Task completion updates.
6. Stop conditions.

Acceptance:

1. Approved workflows can execute.
2. Execution stops on validation failure.
3. Execution stops on scope drift.
4. Completed tasks have evidence.

### Phase 6: Code change pull request submission

Deliver:

1. Code change branch creation.
2. Code change pull request creation.
3. Code change pull request body generation.
4. Links to approved plan pull request and spec hash.
5. Validation evidence summary.

Acceptance:

1. Implementation work is submitted as a separate code change pull request.
2. The code change pull request links to the approved plan pull request.
3. The code change pull request includes validation evidence.
4. The workflow enters awaiting code review.

### Phase 7: GitHub code review tracking

Deliver:

1. Code review comment sync.
2. Code reviewer session creation.
3. In scope review response tasks.
4. Out of scope comment detection.
5. Comment replies with evidence.

Acceptance:

1. The workflow sees code change pull request comments.
2. The workflow addresses in scope comments.
3. The workflow pauses for amendment on scope expanding comments.
4. The workflow continues until code approval is present.

### Phase 8: Session visibility

Deliver:

1. Workflow to session mapping.
2. Sessions stored in `STATE.json`.
3. Command line session listing.
4. Command line session opening.
5. Terminal interface Sessions view.

Acceptance:

1. Every workflow session is visible.
2. Session status survives restart.
3. The user can inspect planner, plan reviewer, executor, validator, code reviewer, amendment, and recovery sessions.

### Phase 9: Steering

Deliver:

1. Command line steering command.
2. Terminal interface steering action.
3. Steering event logging.
4. Scope guarded steering.
5. Pause on steering drift.

Acceptance:

1. The user can steer an active session.
2. Steering appears in the session transcript.
3. Steering appears in the decision log.
4. Scope expanding steering creates an amendment instead of applying directly.

### Phase 10: Amendments

Deliver:

1. `AMENDMENT.md`.
2. Amendment state.
3. Amendment approval.
4. Resume from amendment.
5. GitHub comment links that caused the amendment.

Acceptance:

1. Drift creates an amendment.
2. Execution pauses until amendment approval.
3. Approved amendments update the approved scope.
4. Rejected amendments keep the workflow paused or return to revision.

### Phase 11: Terminal interface polish

Deliver:

1. Workflow panel.
2. Spec review.
3. Task view.
4. Impact view.
5. GitHub view.
6. Change view.
7. Decision log view.
8. Amendment review.

Acceptance:

1. The full workflow can be controlled from the terminal interface.
2. Users can inspect sessions without leaving the workflow.
3. Users can approve, pause, resume, steer, and review amendments.
4. Users can see plan pull request and code change pull request review state.

## 22. Final acceptance criteria

The feature is complete when:

1. A user can start a workflow from the command line interface.
2. Opencode generates spec artifacts without modifying product code.
3. Opencode submits the plan to GitHub as a plan pull request.
4. Opencode tracks GitHub comments and review comments on the plan pull request.
5. Opencode revises plan artifacts to address plan comments.
6. Opencode refuses to execute before plan approval.
7. Opencode records the approved spec hash and approved plan commit from GitHub.
8. Opencode executes approved tasks autonomously.
9. Opencode validates work after task steps.
10. Opencode pauses on scope drift.
11. Opencode creates amendments for scope changes.
12. The user can approve or reject amendments.
13. Opencode submits implementation work as a separate code change pull request.
14. The code change pull request links to the approved plan pull request.
15. Opencode tracks GitHub comments and review comments on the code change pull request.
16. Opencode addresses in scope code review comments.
17. Opencode pauses for amendment when code review comments expand scope.
18. The workflow is marked complete only after code approval.
19. The workflow can be paused and resumed across process restarts.
20. Every planner, plan reviewer, executor, validator, code reviewer, amendment, and recovery session is visible.
21. The user can open any workflow session.
22. The user can steer an active workflow session.
23. Steering instructions are recorded in the decision log.
24. Steering instructions cannot bypass approved scope.
25. Failed, paused, and completed sessions remain visible after restart.
26. The decision log explains every major state transition.
27. The full workflow works without GitHub Actions.

## 23. Recommended first pull request

Build the smallest useful slice first.

Scope:

1. Add workflow artifact storage.
2. Add workflow state machine.
3. Add command line commands for start, status, submit plan, sync GitHub, and sessions.
4. Add `GITHUB.md`.
5. Add plan branch creation.
6. Add plan pull request creation.
7. Add GitHub comment sync for the plan pull request.
8. Add session mapping in `STATE.json`.
9. Add decision log.
10. Use existing sessions without changing the terminal interface yet.

Expected outcome:

This first pull request gives opencode a durable workflow backbone, makes GitHub the source of review and approval, and creates a safe foundation for the executor and code change pull request phases.

## 24. Open decisions

1. Should the plan pull request be merged before execution, or is approval enough?
2. Should the code change branch start from the plan pull request branch, the default branch, or the approved plan commit?
3. Should workflow artifacts be committed by default, ignored by default, or configurable after the code change pull request is complete?
4. Should completed workflow artifacts be archived outside the repository after completion?
5. Should the terminal interface allow multiple active workflows at once?
6. Should validation run in the executor session or always in a separate validator session?
7. Should steering require explicit permission prompts, or should it be treated like normal session input?
8. Should `AMENDMENT.md` replace the approved spec after approval, or layer on top as a separate approved scope delta?
9. Should workflow sessions be hidden from the normal session list, grouped under workflows, or shown in both places?
10. Should opencode reply to every GitHub comment automatically, or prepare replies for user approval?
11. Should GitHub approval come only from review approval, or should configured labels and repository rules also count?
