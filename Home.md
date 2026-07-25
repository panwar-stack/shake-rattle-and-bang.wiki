# OC2

**A coding-agent harness for work that does not fit in one prompt.**
https://github.com/panwar-stack/oc2 

Investigate a repository, edit with permission gates, resume the session later, or divide a larger job among coordinated workers. OC2 keeps the session, tools, repository context, and model provider behind one interface.

```
curl -fsSL https://panwar-stack.github.io/oc2/install | bash
``` 

# Shake, Rattle, and Bang

> A working notebook for all my agentic coding systems, opencode proposals, local model tooling, and reusable engineering workflows.

![Wiki](https://img.shields.io/badge/wiki-knowledge_hub-0969DA)
![Focus](https://img.shields.io/badge/focus-agentic_engineering-2DA44E)
![Status](https://img.shields.io/badge/status-active-8250DF)

---

## Start Here

This wiki is organized around practical engineering notes and proposal drafts. Use it as a map for current ideas, ready-to-use guides, and reusable workflow patterns.

| Need | Start with | Why | Status|
| --- | --- | --- | --- |
| Local FUGU| https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Local-Fugu|  Run one OpenCode turn through multiple private model branches and synthesize a single final answer| Done |
| Sidecar Supervisor| https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Sidecar-Supervisor-for-Agentic-Coding-Harnesses|  Continuously observes the coding session, builds a live model of progress and risk, and provides expert steering | Rejected |
| Sandboxed Execution| https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Sandboxed-Execution-Technical-Spec | Add Docker-backed runtime isolation for built-in shell execution| Done |
| Add Repository memory to opencode|  https://github.com/panwar-stack/opencode/blob/master/packages/opencode/specs/repository-memory.md | Add repository memory to opencode so agents can use recent repository history and high-activity file summaries to localize bugs before reading source| Done |
| Work across multiple root directories | [Multi Root Session Support](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Proposal-spec:-Multi-Root-Session-Support-for-opencode) | Current proposal for multi-directory session support. | Done |
| Review autonomous GitHub workflow ideas | [GitHub Reviewed Autonomous Workflows](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Proposal-spec:-GitHub-Reviewed-Autonomous-Workflows-for-Opencode) | Defines a review-gated workflow from planning to implementation PRs. | Proposal |
| Explore multi-agent coordination | [Agent Teams Proposal](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Opencode:-Agent-Teams-Proposal) | Captures the shape of coordinated background teammate sessions. | Done |
| Run local models from the command line | [llama.cpp CLI Guide](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/llama.cpp-CLI-Guide) | A ready-to-use field guide for `llama-cli`. | NA |
| Turn rough tasks into specs | [Spec Planner Skill](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Spec-planner-skill) | A reusable skill pattern for writing implementation-ready specs. | Done |

---


## Tools And Skills

| Page | Use It For |
| --- | --- |
| [Spec Planner Skill](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/Spec-planner-skill) | Converting rough requirements, feature ideas, and bug themes into concrete Markdown specs. |
| [GitHub PR Review Memory](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/GitHub-PR-Review-Memory) | Capturing historical PR review feedback as reusable, task-specific coding context. |
| [llama.cpp CLI Guide](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/llama.cpp-CLI-Guide) | Running local language models with `llama-cli`, including recipes, flags, and tuning notes. |

---

## Related  Notes

| Resource | Summary |
| --- | --- |
| [Growth Engineering Maturity Curve](https://github.com/panwar-stack/shake-rattle-and-bang/blob/main/growth-engineering%20-stages.md) | A repo-hosted framework for thinking about growth engineering stages and operating maturity. |
| [Agent Teams Examples](https://github.com/panwar-stack/shake-rattle-and-bang/tree/main/agent-teams-examples) | Example prompts, sessions, and outputs from multi-agent experiments. |

---

## Creative Archive

| Page | Notes |
| --- | --- |
| [The Cartographer Of Small Lights](https://github.com/panwar-stack/shake-rattle-and-bang/wiki/The-Cartographer-Of-Small-Lights) | Long-form creative writing kept separate from the engineering proposal index. |

---
