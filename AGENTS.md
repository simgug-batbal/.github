# Repository guidance for AI agents

This repository contains the public BatBal organization landing page.

- [README.md](README.md) is the repository description.
- [profile/README.md](profile/README.md) is the public-facing project profile.

## Conventions and boundaries

- Edit only the requested content. Keep the public profile concise, factual
  and consistent with authorized public information. Verify names, dates,
  project description and links before changing them.
- Do not copy private repository inventories, internal reports, lab data,
  confidential research, credentials or personal administrative details into
  the public profile. Do not expand disclosure beyond what was authorized.
- Keep existing Markdown formatting and preserve unrelated content.
  Do not change visibility, organization membership, repository settings,
  tags or release state as part of profile maintenance.
- Verify Markdown rendering and relative links; there is no application
  build or test suite. Report the actual changes and any unverified facts.

## Multi-agent orchestration

For nontrivial work, the primary agent should act as orchestrator: prefer
Astra (high reasoning effort) for architecture, planning, integration and
final validation. Use the following named Codex subagents when available.

| Role | Preferred model | Reasoning effort | Responsibility |
| --- | --- | --- | --- |
| `explorer` | Luna | Medium | Read-only discovery, dependency and impact analysis |
| `implementer` | Sol | Medium/High | Nontrivial implementation and bug fixes |
| `worker` | Luna | Medium | Routine edits, formatting and documentation |
| `tester` | Sol | Medium/High | Tests, regressions and verification |
| `reviewer` | Astra | High | Independent read-only technical review |

- Select agents by role and task complexity; use higher reasoning effort for
  critical interfaces, hardware design, security or complex regressions.
  Avoid delegation for trivial tasks and unnecessary nested agents.
- Use configured agent names and supported model identifiers; these model
  preferences are not a runtime configuration. If an agent, model or
  subagent facility is unavailable, use an available equivalent or execute
  the task directly. Do not claim a delegation or model selection occurred
  unless confirmed.
- Give each subagent the objective, relevant repository and scoped
  `AGENTS.md` instructions, allowed files, dependencies, expected outputs
  and validation criteria. Delegation never expands authorization.
- Parallelize independent tasks with non-overlapping write ownership.
  Sequence dependent work; keep architectural decisions, shared interfaces
  and integration under the orchestrator's control. Preserve user changes.
- Keep discovery and review read-only. Testers may edit authorized test
  sources, not production sources; no agent may commit, push, publish,
  change settings or operate hardware without explicit authorization.
- The orchestrator must collect results, inspect the combined diff, resolve
  conflicts, run applicable repository checks and obtain independent review
  when warranted. Report actual checks, findings and limitations; distinguish
  verified results from claims. All existing scope and verification rules apply.
