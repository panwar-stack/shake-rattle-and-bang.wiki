If you'd told me on May 1st where this repo would be by late June, I'm not sure I'd have believed the shape of it. Over the last three months I shipped **241 commits** to OpenCode — and more importantly, a handful of features that genuinely changed what the tool *is*. This is the story of those builds, told the way I'd want to read it.

---

## The Big One: Agent Teams

The commit that started everything landed on **May 1st** — `823a99f25e`, *"add agent team orchestration with DB-backed team service, team tools, and HTTP API."* Sixty-two files. Twelve thousand lines. One normal session becomes a **lead**, and every teammate is a real child session that runs the normal prompt loop.

The architecture decision I'm proudest of: **there is no central scheduler.** Teams aren't a separate runtime. Coordination is the lead and teammates choosing tools, with state persisted to SQLite and mailbox messages injected back as synthetic user messages. That bet paid off every single week after.

Then came the supporting machinery, shipped incrementally:
- **Mailbox coordination** with per-recipient delivery rows and wake semantics (early May)
- **`team_report`** tool + `/team-report` slash command, with a **deterministic evaluation DAG** that flags shallow usage, missing dependencies, and pending delivery on closed teams (May 12–14)
- **Recursive child-session export** so `opencode export` captures the whole team's work (May 12)
- **Shared task lists**, **plan-mode** (deny rules + mailbox approval), and **dependency unblocking** (mid-May)

By late May the system was real enough to harden: **usage metrics** that distinguish "spawn and summarize" anti-patterns from genuine coordination work, plus a **lead checklist** and continuous-decomposition guidance baked into the prompts.

### Daemon teammates (June 12)
Long-lived teammates with `lifecycle: "daemon"` — for monitoring, sentinels, and rolling checklists. They initialize through one normal prompt cycle, then sit at `idle` and communicate via the mailbox. Critically: they do **not** satisfy `depends_on` just by idling. Clean lifecycle invariants, no polling loops.

### Model variant selection (June 7)
Teammates inherit the lead's model, but when the active model exposes variants, the lead prompt lists exact keys and can pass `variant` to `team_spawn`. Invalid variants fail loudly instead of falling back. Variants get resolved at spawn time and frozen into the member row.

---

## Local Compound Model Orchestration

Mid-June I tackled something different: running **local compound models** from a normal session. The idea — fan one prompt out to inline branch models, **judge** the outputs, and **synthesize** one answer, with no remote provider.

- **Compound config validation → branch runner → judge synthesis** (June 14)
- The **`local_fusion` tool** with named configs, read-only default tool policies per branch, and judge/synthesizer running tools-disabled (June 15)
- **Write isolation** so branch writes stay outside session roots (June 15, then hardened June 25)

This arc had two follow-on iterations worth naming honestly:
- **Logu** — a local model with a runtime adapter, tool delegation, adaptive direct-provider routing, and child-stage tool policies (June 24–25). After validating the design, I **removed it** (`5978cb401e`) and generalized the fusion policies it had validated.
- **Fugu** — the current iteration: virtual model visibility, runtime adapter, session streaming, config validation, **judge collection + output logging**, branch evaluator guidance, and **live status events** surfaced across core, app, and TUI (June 26–27).

Shipping-then-pruning isn't failure; it's how the surviving design (Fugu) got clean.

---

## Repository Memory

The memory system went from concept to default-on in about ten days (May 16–24):

- **GitHub review memory** with a SQLite index (4,029-line commit), a diff-aware review command, PR-state indexing, and ranking closed-PR context first (May 16)
- **Repository memory storage**, a **commit-indexing CLI**, **high-activity file summaries**, exposed **memory tools**, and an **API + eval** (May 22–24)
- **Enabled by default**, with an index-progress indicator (May 24)

The discipline here mattered: memory is **historical**. Every hint is a *localization* suggestion an agent must verify against current source before editing. That contract is documented and enforced.

---

## Session Roots & Multi-Root Context

A session can now span **multiple working roots** (May 18–June 11): a root storage API, multi-root prompt context wiring, TUI root management with persistence across restarts, and a `/roots` command alias. Exported descendant sessions (May 20) round out the multi-root story.

---

## Security & Tooling

- **Docker shell sandbox** (May 28): a sandbox schema + runtime with allowlist networking, approval gates for full network access, tightened mounts, and lowercase proxy env. Shell sandboxing got real.
- **OpenGrep search tool** (May 26): structural, syntax-aware search added to the tool registry, gated on availability, with the agent guidance retuned to *prefer OpenGrep over grep*.

---

## Built-in Commands & DX

A cluster of command work made the agent's workflow itself better:
- `/clarify` — narrow underspecified requests before planning (May 29)
- `/spec-planner` — repo-style implementation specs with verification slices (May 18)
- `/init` v2 with guided `AGENTS.md` setup + required coding principles (May 18, merged May 30)
- `/team-report` and `/learn` bundling (May 18)

Plus a small but loved one: **AI processing time** persisted and shown in the prompt footer (May 17).

---

## The Honest Chapter: Build, Then Remove

Two subsystems got built and then deleted — and I want to name both, because the deletions were the point:

- **The Supervisor** (May 31–June 1): a whole session-settings + recommendations + activity-timeline subsystem with model variants and a TUI dialog. After it ran for a week I **removed it entirely** (`ac442e8bb7`, `9aa61a0fcf`, `d0d228d75f` — runtime service, session contracts, client surfaces, persistence, stale specs). Variant-aware team orchestration absorbed the lessons.
- **Logu**, as noted above.

About 15% of the commit log is `refactor`/`fix`/removal work. That ratio is the feature being maintainable.

---

## By the Numbers

| Metric | Value |
|---|---|
| Commits (last 3 months) | **241** |
| Largest single commit | 62 files, +12,146 lines (agent teams) |
| Major feature arcs | Agent teams, local fusion, repository memory, session roots, sandboxing, OpenGrep, built-in commands |
| Subsystems built then removed | Supervisor, Logu |
| Span | May 1 → June 27, 2026 |

---

The throughline across all of it: **make coordination and context into first-class, persisted, tool-driven state** — and don't be afraid to delete what doesn't earn its place. Teams, memory, fusion, and roots all share that DNA. On to the next quarter.
