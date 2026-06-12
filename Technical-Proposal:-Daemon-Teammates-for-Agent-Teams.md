
This proposal introduces daemon teammates as a first class lifecycle primitive for agent teams. A daemon teammate is a long lived team member that remains registered for the lifetime of a team and continuously owns an open ended assignment provided by the lead.

Unlike ordinary task teammates, daemon teammates do not complete after a single assistant turn. They initialize, perform useful work, communicate through the existing team mailbox, then become idle until they receive new input or are cancelled. This enables monitoring, sentinels, rolling checklists, coordination support, and other persistent team services without adding domain specific watcher tools or unbounded model loops.

## 2. Goals

1. Add a generic daemon teammate lifecycle to agent teams.

2. Preserve existing finite teammate behavior by default.

3. Allow leads to define daemon assignments through `role_prompt`.

4. Keep daemon communication on the existing team mailbox system.

5. Ensure daemon teammates are cancelled when the team shuts down.

6. Avoid building log watchers, timers, command watchers, health checks, or other trigger providers in the initial implementation.

7. Provide deterministic reporting and evaluation for daemon lifecycle health.

## 3. Non Goals

1. This proposal does not add domain specific monitoring tools.

2. This proposal does not implement an infinite language model loop.

3. This proposal does not use repeated `team_get_messages` calls as a polling mechanism.

4. This proposal does not make daemon teammates satisfy ordinary `depends_on` relationships.

5. This proposal does not guarantee daemon recovery after process restart.

6. This proposal does not add interactive trigger management to the terminal interface.

## 4. Terminology

A daemon teammate is a team member whose assignment remains valid until the team closes.

```ts
type DaemonTeammate = {
  lifecycle: "daemon"
  assignment: string
  lifetime: "team"
}
```

A task teammate is the current finite teammate model. It receives a bounded assignment, finishes its current run, records a final result, and enters a completed state.

## 5. Current State

Agent teams currently support background child sessions that communicate with the lead through mailbox messages. The existing spawn tool starts a child session, waits for that child session to finish, stores the final result, marks the team member as completed, and notifies the lead.

The data model supports member statuses such as starting, active, idle, completed, cancelled, and blocked, but it does not distinguish finite task teammates from long lived daemon teammates.

Team shutdown already closes the team, cancels non terminal members, and cancels member sessions through existing run state management. Existing mailbox and wake tools already provide the communication path needed for daemon teammates.

## 6. Proposed Solution

Add a lifecycle field to team members with two supported values:

```ts
"task" | "daemon"
```

The default lifecycle is `task`, preserving the current behavior.

When `lifecycle` is `daemon`, `team_spawn` creates a long lived teammate. The daemon receives the lead supplied assignment and daemon specific prompt guidance, performs an initialization work cycle, and then remains registered as active or idle rather than completed.

Daemon teammates use existing mailbox communication. They can send messages to the lead when their assignment produces actionable information. They can receive messages from the lead and wake when new mailbox input arrives.

The daemon lifecycle ends when the team shuts down, when the daemon is explicitly cancelled, or when initialization fails.

## 7. Data Model Changes

Extend `team_member` with the following fields:

```ts
team_member {
  lifecycle: "task" | "daemon"
  daemon_state: "initializing" | "running" | "idle" | "cancelled" | "error" | null
  daemon_last_active: integer | null
  daemon_error: text | null
}
```

Default behavior:

1. Existing rows default to `lifecycle = "task"`.

2. `daemon_state` remains null for task teammates.

3. Existing task teammates keep the current completion semantics.

4. Daemon teammates do not use `completed` as their normal terminal state.

Expected lifecycle transitions:

```txt
task:
starting to active to completed or cancelled

daemon:
starting to active to idle to active to idle to cancelled

failure:
starting, active, or idle to cancelled
```

Daemon specific lifecycle details should be stored in `daemon_state` to avoid broad churn in the existing member status enum and to preserve current team displays.

## 8. Tool Surface Changes

Extend `team_spawn` with an optional lifecycle parameter:

```ts
team_spawn({
  name: string
  agent_type: string
  role_prompt: string
  lifecycle?: "task" | "daemon"
  depends_on?: string[]
  wait_for?: string[]
  plan_mode?: boolean
  variant?: string
})
```

Behavior:

1. `lifecycle` defaults to `task`.

2. `lifecycle: "task"` preserves existing finite teammate behavior.

3. `lifecycle: "daemon"` creates a long lived child session and member row.

4. The daemon assignment is the lead supplied `role_prompt` plus daemon prompt guidance.

5. Daemon spawn returns after the daemon initialization cycle, not after team shutdown.

6. After initialization, the daemon is marked idle or active, not completed.

7. Dependencies still apply before daemon initialization begins.

8. Daemon teammates receive mailbox tools.

9. Daemon teammates must not use `team_spawn` or create nested teams.

10. Invalid lifecycle values fail schema validation.

## 9. Execution Model

A daemon teammate runs as a long lived child session with a persistent assignment, but it does not continuously consume model tokens.

Execution flow:

1. The lead spawns a daemon teammate with a durable assignment.

2. The daemon receives the assignment during initialization.

3. The daemon performs one work cycle.

4. If there is no immediate useful work, the daemon becomes idle.

5. The daemon remains registered as a team member.

6. The lead can send new instructions through mailbox messages.

7. Mailbox messages wake idle daemon sessions.

8. Lead broadcasts can wake daemon sessions.

9. Future trigger providers can wake daemon sessions through the same mailbox and wake path.

10. Team shutdown cancels the daemon session.

This design preserves generic behavior while avoiding unbounded loops and polling.

## 10. Prompt Contract

Daemon teammate guidance must include the following instructions:

1. You are a daemon teammate.

2. Your assignment is long lived and remains active until the team shuts down.

3. Do not treat the first response as final completion.

4. Work in cycles: inspect, act, report, then wait when there is no useful work.

5. Use `team_send_message` to alert the lead when your assignment discovers something actionable.

6. Use `team_get_messages` at natural boundaries, not inside a polling loop.

7. If the assignment requires periodic or external triggers, explain the missing trigger instead of inventing an unbounded loop.

8. Never mark yourself done unless explicitly cancelled or told the daemon assignment is over.

Lead guidance must include the following instructions:

1. Use daemon teammates for monitoring, sentinels, rolling checklists, and long lived assignments.

2. Do not use daemon teammates for ordinary finite research or implementation work.

3. Give daemon teammates clear reporting criteria so they do not spam the lead.

4. Shut down the team when daemon monitoring is no longer needed.

## 11. Reporting And Evaluation

Extend `team_report` with daemon metrics:

```ts
type TeamDaemonMetrics = {
  daemon_member_count: number
  active_daemon_count: number
  idle_daemon_count: number
  daemon_error_count: number
}
```

Add deterministic findings:

1. `daemon_without_activity`

   A daemon teammate initialized but never sent or received any mailbox messages after initialization.

2. `daemon_error`

   A daemon teammate entered `daemon_state: "error"`.

3. `daemon_left_active_on_shutdown`

   A team closed, but a daemon member was not cancelled.

4. `daemon_used_for_finite_task`

   A daemon teammate completed or returned a final result shaped message immediately after spawn without long lived behavior.

## 12. Terminal Interface And Server Interface

Terminal interface requirements:

1. Show daemon teammates distinctly in the team panel.

2. Show daemon state values such as running, idle, cancelled, or error.

3. Do not add interactive daemon trigger management in the initial implementation.

Server interface requirements:

1. Include `lifecycle`, `daemon_state`, `daemon_last_active`, and `daemon_error` in team member response schemas where team member schemas are already returned.

2. Update generated client types if server schema changes require it.

## 13. Failure Handling

1. Invalid lifecycle values fail schema validation.

2. If daemon initialization fails, mark the member cancelled and record `daemon_error`.

3. If a daemon produces a final answer during initialization, do not mark it completed. Mark it idle unless the run failed.

4. If a daemon cannot perform its assignment without an external trigger, it should report the missing trigger to the lead and become idle.

5. Team shutdown must cancel daemon sessions even if a daemon is currently active.

6. Dependencies on daemon teammates must not be satisfied merely because a daemon initialized.

## 14. Implementation Plan

### Phase 1: Persist Daemon Lifecycle

Scope:

1. Add `lifecycle`, `daemon_state`, `daemon_last_active`, and `daemon_error` to team member storage.

2. Add an additive database migration.

3. Update team member creation, status updates, and serialization.

4. Preserve existing rows as task teammates.

5. Add service tests for task compatibility and daemon persistence.

Verification:

```txt
cd packages/opencode && bun typecheck
cd packages/opencode && bun test test/team/team.test.ts
cd packages/opencode && bun test test/tool/team_spawn.test.ts
```

Review gate:

Use a fresh read only reviewer to confirm that the migration is additive, existing task teammates still complete, and daemon fields do not affect current tool output unless lifecycle is daemon.

### Phase 2: Add Daemon Spawn Semantics

Scope:

1. Add `lifecycle?: "task" | "daemon"` to `team_spawn`.

2. Split finite teammate completion from daemon initialization.

3. For daemon teammates, run initialization and then mark the member idle or active, not completed.

4. Ensure daemon spawn returns after initialization.

5. Preserve dependency behavior for task teammates.

6. Prevent daemon initialization from satisfying downstream dependencies.

7. Add tests for daemon spawn, dependency blocking, initialization failure, and shutdown cancellation.

Verification:

```txt
cd packages/opencode && bun typecheck
cd packages/opencode && bun test test/tool/team_spawn.test.ts
cd packages/opencode && bun test test/tool/team_shutdown.test.ts
```

Review gate:

Use a fresh read only reviewer to confirm that finite teammate behavior is unchanged and daemon teammates cannot accidentally unblock dependent task teammates as if they completed.

### Phase 3: Add Prompting, Reporting, And Documentation

Scope:

1. Add daemon specific teammate prompt guidance.

2. Update lead guidance and relevant team tool descriptions.

3. Extend `team_report` with daemon metrics and deterministic findings.

4. Update agent team documentation with daemon teammate behavior and examples.

5. Update team lifecycle documentation with daemon invariants.

6. Update terminal and server surfaces if member lifecycle is exposed.

Verification:

```txt
cd packages/opencode && bun typecheck
cd packages/opencode && bun test test/tool/team_report.test.ts
cd packages/opencode && bun test test/team/team_eval.test.ts
cd packages/opencode && bun test test/server/httpapi_team.test.ts
cd packages/web && bun typecheck
./packages/sdk/js/script/build.ts
```

Review gate:

Use a fresh read only reviewer to confirm that documentation matches implemented behavior, report findings are deterministic, and no domain specific trigger provider is described as part of the initial daemon implementation.

## 15. Testing Strategy

Service tests:

1. Existing task teammates persist and complete exactly as before.

2. Daemon teammate metadata is persisted correctly.

3. Daemon state transitions are durable.

Tool tests:

1. `team_spawn` defaults to task lifecycle.

2. `team_spawn` accepts daemon lifecycle.

3. Daemon initialization returns without marking the member completed.

4. Initialization failure records daemon error details.

5. Daemon teammates are cancelled during team shutdown.

Dependency tests:

1. Task dependencies still work.

2. Daemon initialization does not satisfy dependent task requirements.

Reporting tests:

1. Daemon counts are accurate.

2. Idle and active daemon counts are accurate.

3. Error findings are deterministic.

4. Shutdown findings detect daemons left active after closure.

Compatibility tests:

1. Existing team tool output remains stable for task teammates.

2. Server responses remain compatible unless daemon fields are explicitly exposed.

## 16. Risks And Mitigations

Risk: Daemon teammates may be misused for finite work.

Mitigation: Add lead prompt guidance, report findings, and documentation examples that distinguish daemon assignments from ordinary tasks.

Risk: Daemons may spam the lead.

Mitigation: Require reporting criteria in lead guidance and instruct daemons to report only actionable findings.

Risk: Daemons may simulate monitoring through polling.

Mitigation: Prompt guidance must forbid polling loops and require daemons to explain missing trigger requirements.

Risk: Existing team displays may break if status values change.

Mitigation: Keep daemon details in daemon specific fields and preserve the existing status enum where possible.

Risk: Dependency semantics may become ambiguous.

Mitigation: Daemon initialization must not satisfy `depends_on`. Future explicit handoff behavior can be designed separately.

## 17. Acceptance Criteria

1. Existing task teammate behavior is unchanged by default.

2. A daemon teammate can be spawned through `team_spawn`.

3. Daemon teammates initialize and remain idle or active rather than completed.

4. Daemon teammates communicate through existing mailbox tools.

5. Daemon teammates are cancelled during team shutdown.

6. Daemon lifecycle metadata is persisted and serialized where applicable.

7. `team_report` includes daemon metrics and deterministic daemon findings.

8. Documentation clearly explains daemon behavior, appropriate usage, and limitations.

9. No domain specific trigger provider is introduced in the initial implementation.

10. All specified verification commands pass from the correct package directories.

## 18. Future Work

After the generic daemon lifecycle is implemented, optional trigger providers can be added as independent wake or input mechanisms:

1. File watcher trigger.

2. Command output trigger.

3. Timer or schedule trigger.

4. Hypertext transfer protocol health check trigger.

5. Model context protocol event trigger.

6. Team event trigger.

7. Repository change trigger.

These future providers should wake or feed daemon teammates through the same mailbox and wake path. They should not be part of the base daemon abstraction.

## 19. Open Questions

1. Should daemon teammates ever satisfy dependencies?

   Default answer: no. Daemon teammates are lifecycle services, not finite producers. A dependent teammate should rely on a separate finite setup or explicit handoff member.

2. Should daemon lifecycle use `daemon_state` or new member status values?

   Default answer: use `daemon_state` to minimize status enum churn and preserve existing displays.

3. Should daemon teammates restart after process crashes?

   Default answer: no for the initial implementation. Persist lifecycle state for observability only.

4. Should the lifecycle option be named `lifecycle`, `mode`, or `kind`?

   Default answer: use `lifecycle`, because it describes task versus daemon lifetime without conflicting with agent modes or plan mode.
