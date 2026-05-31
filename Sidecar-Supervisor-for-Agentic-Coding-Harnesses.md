# Technical Proposal and Exploration

## 1. Summary

Agentic coding systems are becoming capable of editing repositories, running commands, creating tests, debugging failures, and preparing code changes with limited human involvement. As these systems become more autonomous, the main bottleneck shifts from code generation to session control: knowing whether the agent is on track, whether it is wasting steps, whether it is editing the wrong area, whether it is validating correctly, and whether the current action should be allowed to continue.

This proposal explores a sidecar supervisor for agentic coding harnesses. The sidecar continuously observes the coding session, builds a live model of progress and risk, and provides expert steering when the agent drifts from the intended task. The sidecar is not the primary coder. It is an external expert monitor that improves session legibility, reduces wasted effort, enforces validation discipline, and creates safer escalation paths for high impact changes.

The recommended rollout is incremental:

1. Crawl: read only observability and after action review.
2. Walk: inline critique, validation checks, and sparse expert nudges.
3. Run: governed supervision with pause, fork, rollback, routing, and policy enforcement.

The central design principle is simple: the sidecar should intervene on trajectory errors, not stylistic preferences.

## 2. Problem

Modern coding agents can perform long sequences of tool calls across repository search, file editing, shell execution, test running, and explanation. However, they still exhibit recurring session level failures:

1. They begin implementation before reproducing the failure.
2. They inspect or edit the wrong subsystem.
3. They repeatedly run similar failed commands without learning from the result.
4. They perform broad refactors during narrow bug fixes.
5. They declare success after partial or unrelated validation.
6. They ignore security, migration, privacy, or data deletion risk.
7. They produce changes that are hard for humans to review because the path was opaque.
8. They spend excessive time on low value exploration.
9. They miss the moment when a human should be pulled in.

Most current harnesses focus on enabling the coding agent to act. Fewer focus on supervising the agent while it acts. A sidecar supervisor fills that gap.

## 3. Goals

The sidecar should:

1. Maintain a live understanding of the coding session.
2. Detect common trajectory errors before they compound.
3. Improve test driven and evidence driven behavior.
4. Reduce redundant exploration and repeated failures.
5. Surface risky actions in time for meaningful intervention.
6. Produce concise expert guidance that the agent can act on.
7. Preserve a useful audit trail for humans.
8. Support progressive autonomy, where the agent earns more freedom in familiar low risk contexts.
9. Generate data that can later train better monitors, reward models, and intervention policies.

## 4. Non Goals

The sidecar should not:

1. Replace the primary coding agent.
2. Compete constantly with the coding agent.
3. Interrupt for subjective style preferences.
4. Depend on private reasoning traces.
5. Require full repository wide static analysis before every action.
6. Block normal coding flow unless there is meaningful risk or repeated drift.
7. Become a general purpose chat reviewer with unclear authority.

## 5. Core Concept

The sidecar observes the same artifacts that a senior engineer would use to supervise a live coding session:

1. User request.
2. Agent plan.
3. Files read.
4. Files edited.
5. Commands run.
6. Test results.
7. Error traces.
8. Diff shape.
9. Scope of touched code.
10. Session duration and action count.
11. Repeated behavior.
12. Final claims.

The sidecar converts those artifacts into a live session state:

```text
Goal:
Fix the failing billing reconciliation edge case.

Current hypothesis:
The agent believes the bug is caused by decimal rounding.

Evidence:
The failing trace points to invoice aggregation.
The agent inspected parser code but not aggregation code.

Risk:
Medium. The agent is editing code outside the likely failure path.

Recommended steering:
Ask the agent to reproduce the failing test and inspect aggregation before continuing.
```

The sidecar then chooses whether to stay silent, nudge, warn, pause, fork, or escalate.

## 6. System Architecture

### 6.1 Components

```text
Primary coding agent
The actor that reads files, edits code, runs commands, and produces the proposed change.

Coding harness
The runtime environment that exposes tools, repository access, shell execution, test execution, and session state.

Sidecar observer
The component that records structured events from the session.

Session state builder
The component that turns raw events into a compact model of goal, evidence, progress, risk, and open questions.

Trajectory monitor
The component that detects loops, drift, missing validation, risky edits, and evidence mismatch.

Expert critic
A stronger or more specialized model that produces guidance only when the monitor triggers it.

Policy engine
The component that decides whether to stay silent, nudge, warn, pause, fork, or escalate.

Validation runner
The component that runs safe checks, such as targeted tests, static checks, format checks, and security checks.

Memory and feedback store
The component that records accepted interventions, rejected interventions, final outcomes, reviewer feedback, and recurring user preferences.

Human review interface
The component that presents concise session summaries, risk flags, and decision points.
```

### 6.2 Event Flow

```text
User request arrives.

Primary coding agent creates or implies a plan.

Sidecar records the task goal and initial assumptions.

Agent reads files, edits code, and runs commands.

Observer emits structured session events.

Session state builder updates the live state.

Trajectory monitor checks for failure patterns.

Policy engine decides whether intervention is needed.

If needed, expert critic produces a concise grounded steering message.

The coding agent adjusts course or the human is asked to review.

Validation runner verifies the final state.

Sidecar produces an after action report.
```

## 7. Sidecar Actions

The sidecar should have a small and predictable action vocabulary.

### 7.1 Stay Silent

Used when the agent is making measurable progress and risk is low.

Example:

```text
No intervention. The agent reproduced the issue, edited the likely failing path, and is running a relevant regression test.
```

### 7.2 Nudge

Used for small corrections.

Example:

```text
The failing trace points to invoice aggregation, but the current edit is in parsing. Inspect the aggregation path before changing more files.
```

### 7.3 Ask

Used when missing information blocks safe progress.

Example:

```text
The requested behavior is ambiguous for zero amount invoices. Ask the user or inspect existing product behavior before choosing semantics.
```

### 7.4 Warn

Used when the agent appears to be drifting, looping, or validating incorrectly.

Example:

```text
You have run the same failing test three times after similar edits. Stop editing and isolate the smallest failing input first.
```

### 7.5 Pause

Used when the next action has high blast radius.

Example:

```text
This change touches authentication and database migration code. Pause for explicit review before continuing.
```

### 7.6 Fork

Used when there are multiple plausible hypotheses.

Example:

```text
Create a sandbox branch that tests the rounding hypothesis without modifying production paths. Compare with the aggregation hypothesis before committing.
```

### 7.7 Escalate

Used when correctness depends on human product, security, or architecture judgment.

Example:

```text
This changes permission semantics. Escalate to a human owner with a concise summary of the decision required.
```

## 8. Crawl Walk Run Rollout

## 8.1 Crawl: Observer and After Action Reviewer

The crawl phase is intentionally simple. The sidecar has no authority to change the session. It observes and reports.

### Capabilities

1. Record structured events.
2. Detect obvious session level issues.
3. Produce a health summary.
4. Produce an after action review.
5. Create labeled examples for future monitor training.

### Example Checks

```text
The agent edited files but did not run tests.

The agent changed files outside the requested scope.

The agent repeatedly read the same files.

The agent fixed code without reproducing the failure.

The agent added behavior without a regression test.

The agent declared success despite failing validation.

The final explanation does not match the observed test result.
```

### Deliverables

1. Event schema.
2. Session timeline view.
3. Session health score.
4. After action report.
5. First taxonomy of failure patterns.

### Success Criteria

1. The sidecar captures all key session events.
2. Human reviewers find after action reports useful.
3. The failure taxonomy identifies recurring real issues.
4. The sidecar produces low noise observations.

## 8.2 Walk: Inline Critic and Validation Strategist

The walk phase introduces sparse live interventions. The sidecar can nudge or warn, but should still avoid hard blocking except for clearly configured policy violations.

### Capabilities

1. Review the plan before implementation.
2. Suggest reproduction before repair.
3. Detect localization drift.
4. Detect repeated failed behavior.
5. Inspect diffs after meaningful edits.
6. Recommend targeted tests.
7. Run safe validation commands in a sandbox.
8. Flag risky files or risky behavior.
9. Require a final evidence summary before completion.

### Example Triggers

```text
Agent edits before observing failure.

Agent touches more than three unrelated subsystems.

Agent repeats a failed command without a new hypothesis.

Agent changes public application programming interface behavior without tests.

Agent modifies authentication, authorization, billing, migration, encryption, or deletion logic.

Agent claims success without a passing relevant validation signal.
```

### Deliverables

1. Live intervention policy.
2. Targeted test recommendation module.
3. Risk sensitive file classification.
4. Diff review module.
5. Intervention feedback capture.

### Success Criteria

1. Interventions are accepted or acted upon by the coding agent at a useful rate.
2. Redundant action rate decreases.
3. Correct localization happens earlier.
4. Relevant validation rate increases.
5. Human reviewers report improved trust and legibility.

## 8.3 Run: Governed Supervisory Control Plane

The run phase gives the sidecar bounded authority. The sidecar can pause risky actions, fork alternatives, roll back bad edits, route to specialist reviewers, and enforce validation gates.

### Capabilities

1. Pause destructive or high risk commands.
2. Require approval for sensitive file classes.
3. Enforce test gates before completion.
4. Create checkpoints after known good states.
5. Roll back bad edits.
6. Retry failed subtasks without restarting the full session.
7. Route security, performance, data migration, or architecture changes to specialist reviewers.
8. Select stronger models for high risk critique.
9. Generate pull request review notes.
10. Learn autonomy preferences from past developer feedback.

### Deliverables

1. Policy based permission system.
2. Checkpoint and rollback mechanism.
3. Specialist routing framework.
4. Progressive autonomy model.
5. Governance dashboard.
6. Evaluation report across real coding sessions.

### Success Criteria

1. Risky actions are surfaced before damage occurs.
2. Agent autonomy increases in trusted contexts and decreases in unfamiliar or risky contexts.
3. Fewer bad patches reach human review.
4. Human review time decreases without reducing correctness.
5. The system produces auditable evidence for major interventions.

## 9. Trajectory Error Taxonomy

The sidecar should focus on trajectory errors. These are failures in the path the agent is taking, independent of whether the final answer might accidentally pass.

### 9.1 Wrong Localization

The agent is inspecting or editing the wrong area of the codebase.

Signal:

```text
Error trace references module A.
Agent is editing module B.
No evidence connects module B to the failure.
```

### 9.2 No Reproduction

The agent begins repair before proving the issue exists.

Signal:

```text
No failing command, test, log, or minimal example was observed before edits.
```

### 9.3 Looping

The agent repeats low value actions.

Signal:

```text
Same command, same failure, similar edit, no new hypothesis.
```

### 9.4 Premature Success

The agent claims the task is complete without sufficient validation.

Signal:

```text
Only format checks passed.
Relevant tests were not run.
Failing test still fails.
Final claim conflicts with observed output.
```

### 9.5 Scope Creep

The task expands beyond the user request.

Signal:

```text
Small bug fix produces broad refactor across unrelated modules.
```

### 9.6 Risky Blind Edit

The agent modifies high impact paths without stronger validation.

Signal:

```text
Touched authentication, authorization, billing, data deletion, encryption, migration, or infrastructure code.
```

### 9.7 Evidence Mismatch

The stated hypothesis does not match observed outputs.

Signal:

```text
Agent says failure is caused by rounding.
Trace shows missing record join.
```

### 9.8 Validation Mismatch

The agent runs tests that do not validate the change.

Signal:

```text
Edited billing reconciliation.
Ran only user interface snapshot tests.
```

## 10. Data Model

The sidecar should avoid relying on hidden reasoning. It should use explicit observable artifacts.

### 10.1 Session Event

```json
{
  "event_id": "string",
  "timestamp": "string",
  "actor": "coding_agent | sidecar | human | harness",
  "event_type": "plan | read | edit | command | test | observation | intervention | approval | rollback",
  "target": "file path, command, or tool name",
  "summary": "short human readable summary",
  "raw_pointer": "link or identifier for full artifact",
  "risk_tags": ["billing", "migration"],
  "validation_tags": ["unit_test", "integration_test"],
  "outcome": "success | failure | unknown"
}
```

### 10.2 Session State

```json
{
  "goal": "string",
  "current_hypothesis": "string",
  "evidence_for": ["string"],
  "evidence_against": ["string"],
  "files_touched": ["string"],
  "tests_run": ["string"],
  "open_risks": ["string"],
  "progress_status": "on_track | uncertain | drifting | blocked | high_risk",
  "recommended_action": "stay_silent | nudge | ask | warn | pause | fork | escalate"
}
```

### 10.3 Intervention Record

```json
{
  "intervention_id": "string",
  "trigger": "looping | wrong_localization | missing_validation | risky_edit",
  "message": "string",
  "authority": "advisory | warning | blocking",
  "accepted": true,
  "agent_response": "string",
  "human_feedback": "helpful | noisy | wrong | unknown",
  "final_outcome": "resolved | unresolved | reverted | unknown"
}
```

## 11. Intervention Policy

The sidecar should be quiet by default.

```text
Stay silent when the agent is making measurable progress.

Nudge when the agent drifts from evidence.

Warn when the agent repeats failed behavior.

Pause when the next action has high blast radius.

Escalate when correctness requires product, security, legal, or architecture judgment.

Require validation before completion.
```

The sidecar should optimize for useful interventions, not frequent interventions.

## 12. Evaluation Plan

### 12.1 Outcome Metrics

1. Resolution rate.
2. Patch acceptance rate.
3. Regression rate.
4. Human review time.
5. Final validation quality.
6. Security issue rate.
7. Rollback rate.

### 12.2 Process Metrics

1. Time to correct localization.
2. Number of redundant tool calls.
3. Number of repeated failed commands.
4. Number of irrelevant files touched.
5. Number of scope drift events.
6. Number of missing validation events.
7. Number of risky blind edits.

### 12.3 Intervention Metrics

1. Intervention precision.
2. Intervention recall.
3. Human acceptance rate.
4. Agent compliance rate.
5. Interruption cost.
6. False pause rate.
7. Helpful nudge rate.

### 12.4 Learning Metrics

1. Improvement in sidecar judgment over repeated sessions.
2. Reduction in noisy interventions for the same developer.
3. Better autonomy calibration over time.
4. Increase in accepted recommendations.
5. Decrease in repeated failure patterns.

## 13. Research Grounding

The sidecar idea is supported by recent work across several related areas:

1. Agent harness design, which frames code and execution as part of the runtime substrate for agent reasoning and verification.
2. Process reward models for software engineering agents, which detect trajectory level errors and provide inference time course correction.
3. Reflection driven control, which uses continuous risk evaluation and targeted guidance during code generation.
4. Behavioral trajectory monitoring for computer use agents, where lightweight always on monitoring activates stronger correction only when risk is detected.
5. Human oversight research, which shows that effective supervision requires surfacing decision critical moments during live execution.
6. Real world coding agent interaction studies, which show that users frequently correct, interrupt, and override coding agents.
7. Simpler agentless software repair approaches, which provide a cautionary baseline: much value can come from structured localization, repair, and validation rather than unrestricted autonomy.

## 14. Open Questions

1. What level of access should the sidecar have to the coding harness?
2. Should the sidecar be model based, rule based, or hybrid?
3. Which interventions should be advisory versus blocking?
4. How should the system classify high risk files and commands?
5. What is the right threshold for pausing a session?
6. How should developer preferences be learned without making unsafe assumptions?
7. How can the sidecar avoid becoming noisy?
8. How should the sidecar evaluate partial progress?
9. How should it handle multiple coding agents working on the same repository?
10. What data should be retained for learning, audit, and privacy?

## 15. Proposed Prototype

### Phase 1: Instrumentation

Build structured logging for all agent actions, file changes, command outputs, and final claims.

Output:

```text
Session timeline
Diff summary
Validation summary
Risk tags
After action review
```

### Phase 2: Rule Based Monitor

Add deterministic checks for common failures.

Initial rules:

```text
No edit before reproduction.
No completion without validation.
Flag repeated command failures.
Flag sensitive file edits.
Flag broad scope expansion.
Flag final claim mismatch.
```

### Phase 3: Expert Critic

Invoke a stronger model only when a rule triggers or risk is high.

Inputs:

```text
User goal
Current plan
Recent events
Relevant diffs
Test outputs
Risk tags
```

Output:

```text
One concise steering recommendation.
```

### Phase 4: Controlled Interventions

Allow the sidecar to post nudges and warnings during the session.

Constraints:

```text
No more than one intervention per meaningful state change.
No style feedback unless it affects correctness.
Every intervention must cite observable evidence.
```

### Phase 5: Governance

Add pause, approval, checkpoint, rollback, and specialist review routing.

Gates:

```text
Authentication changes
Authorization changes
Billing changes
Data deletion changes
Database migrations
Encryption changes
Production deployment changes
Large cross module refactors
```

## 16. Recommended Initial Product Shape

The first useful version should be small:

```text
A sidecar panel next to the coding agent session.

It shows:
Goal
Current hypothesis
Files touched
Tests run
Open risks
Session health
Latest recommendation
Final review summary
```

The first live intervention should be narrow:

```text
Do not allow the agent to mark the task complete unless a relevant validation signal exists.
```

This one gate alone would catch a large class of premature success failures.

## 17. Conclusion

Agentic coding systems need more than autonomy. They need live supervision, validation discipline, risk awareness, and progressive trust. A sidecar supervisor provides that layer without replacing the coding agent.

The best path is incremental. Start with observability. Add sparse expert critique. Then introduce governed control only where the evidence shows clear value.

The long term opportunity is a supervisory harness that makes coding agents more reliable, auditable, and safe while preserving the productivity gains of autonomous software development.
