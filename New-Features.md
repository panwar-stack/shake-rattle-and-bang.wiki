# New Features my fork of opencode https://github.com/panwar-stack/opencode 

- **Multi-Root Sessions**  
  Work across multiple project directories in a single session. Add, rename, remove, and inspect roots from the TUI with `/roots`, while tools and prompt context stay aware of every registered workspace.

- **Review Memory**  
  OpenCode can now learn from historical GitHub PR feedback. The new `opencode memory` workflow indexes past review comments, queries recurring guidance, and surfaces compact cited feedback during current reviews.

- **Agent Teams**  
  Lead sessions can coordinate teammate agents with persisted team state, mailbox messaging, planning approval, lifecycle events, and safer shutdown behavior.

- **Team Reports and Evaluation**  
  New `team_report` tooling and `/team-report` command generate post-run effectiveness summaries, including throughput, dependencies, mailbox behavior, token/cost usage, and deterministic evaluation findings.

- **Built-In Workflow Accelerators**  
  New bundled commands and skills support spec planning, implementation from specs, improved repo initialization, learning capture, review memory, and team reporting.

- **AI Processing Time in the TUI**  
  The prompt footer now shows cumulative AI processing time, giving users a clearer view of actual model work instead of just wall-clock session age.

- **Recursive Session Export**  
  `opencode export` now includes child sessions recursively, preserving subagent and teammate work alongside the parent session.

- **SDK and API Coverage for New Capabilities**  
  Generated SDK/OpenAPI surfaces now include session-root management and team-evaluation APIs, making the new multi-root and team-reporting features available to integrations.

- **Better Agent Team Guardrails**  
  Team coordination is stricter and more predictable: nested team creation is blocked, teammate prompts expose the full coordination toolset, and messaging behavior is more reliable.

- **Updated Product Docs**  
  README and docs now better highlight current OpenCode capabilities, especially agent teams, subagents, review memory, and workflow commands.
