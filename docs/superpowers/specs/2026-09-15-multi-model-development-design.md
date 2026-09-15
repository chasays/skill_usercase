# Multi-Model Development Skill Design

## Goal

Replace the Claude-specific plan-review workflow with a model-routed development workflow that applies an explicit default/fallback model chain to planning, coding, fixing, and one or two post-implementation review rounds.

## Scope

The workflow covers repository discovery, implementation planning, model selection, coding, verification, review, bounded automatic fixing, recovery after interruption, and artifact storage. It does not grant permission for production deployment, destructive changes, data migration, spending, or scope expansion.

## Roles

- **Orchestrator:** The active Cindy/Codex session. It selects available model backends, records state, enforces gates, and presents the final result.
- **Planner:** GPT-5.6 Sol by default, with Opus 5 as fallback. It produces the implementation plan but does not edit implementation files.
- **Coder/Fixer:** GPT-5.6 Sol by default, with `weixin-dsv4`/DeepSeek V4 Flash as the coding fallback. It writes code, runs verification, and fixes confirmed findings.
- **Reviewer 1:** A fresh GPT-5.6 Sol session isolated from the coding conversation. It reviews the finished implementation but must not edit it.
- **Reviewer 2:** Opus 5 for conditional cross-model review, with a fresh GPT-5.6 Sol review session as fallback. It must not edit implementation files.

The actual model identifiers and backends are resolved at runtime and recorded. User choices take priority over defaults. Fallbacks follow the declared routing chain and must be disclosed rather than applied silently.

## Workflow

1. **Discovery:** Gather requirements, repository context, constraints, and success criteria.
2. **Plan:** GPT-5.6 Sol produces a concrete plan containing requirements, non-goals, affected files, implementation steps, tests, risks, and acceptance criteria. Use Opus 5 only if the default planner fails.
3. **Approval gate:** Ordinary in-scope work may continue automatically. Pause for user approval when the plan includes destructive actions, production changes, migrations, spending, meaningful scope expansion, or unresolved ambiguity that could change the implementation direction.
4. **Coding:** The Coder implements the approved plan. Planner and reviewer contexts remain read-only.
5. **Verification:** The Coder runs the relevant tests, lint, type checks, builds, or targeted runtime checks and records results.
6. **Review 1:** A new GPT-5.6 Sol review session examines the diff, requirements, plan, and verification evidence without receiving the coding model's hidden reasoning. Findings are classified as blocker, high, medium, or low.
7. **Fix:** Confirmed blockers, high-severity findings, and concrete bugs return to GPT-5.6 Sol for automatic in-scope repair. The Fix phase is separate from the review session and reruns verification.
8. **Review 2:** Opus 5 performs the cross-model review when Review 1 found a blocker/high issue, verification failed, or the fix materially changed behavior. If Opus 5 fails, use another fresh GPT-5.6 Sol review session and disclose the fallback. Otherwise Review 1 may be final.
9. **Completion:** Complete only when verification passes and no unresolved blocker/high finding remains. If Review 2 still has a blocker, stop and request user direction rather than looping indefinitely.

## Review Rules

- Review findings must cite concrete files, behavior, requirements, or verification evidence.
- The Orchestrator rejects speculative or scope-expanding findings.
- Medium and low findings are fixed only when they improve correctness or reduce risk without expanding scope.
- A reviewer may not edit code or hand implementation work to its own review session.
- Review 1 and any GPT-5.6 Sol fallback review must use a fresh context that is separate from coding and fixing, even though the underlying model is the same.
- A coding or fixing session may not declare its own review gate passed.
- If an independent reviewer is unavailable, disclose the fallback before treating the workflow as complete.

## Model Routing

Default routing is phase-specific:

- **Plan:** GPT-5.6 Sol; fallback Opus 5.
- **Coding:** GPT-5.6 Sol; fallback `weixin-dsv4`/DeepSeek V4 Flash.
- **Review 1:** fresh GPT-5.6 Sol session.
- **Fix:** GPT-5.6 Sol in a non-review session; if unavailable, use the declared coding fallback unless the user overrides it.
- **Review 2:** Opus 5; fallback fresh GPT-5.6 Sol review session.
- Use the user's explicitly requested phase model when available; an explicit request overrides these defaults.
- Record exact model identifiers, aliases, backend, effort level, and fallback reason.
- Supported backends may include the active Codex model, Codex native model-routed agents, terminal Claude Code for Opus 5, and the installed DeepSeek subagent integration.
- Backend-specific invocation and failure handling live in `references/model-routing.md` and are loaded only when that backend is selected.

## State and Artifacts

Repository work uses `docs/superpowers/plans/YYYY-MM-DD-<feature>-workflow/`; non-repository work uses `${CODEX_HOME:-$HOME/.codex}/development-workflows/`.

Each run stores:

```text
workflow.json
plan.md
coding-report.md
review-1.md
fix-1.md          # when fixes occur
review-2.md       # when the second review is required
final-report.md
```

`workflow.json` records the task identity, current phase, actual models, artifact paths, input hashes, verification status, findings, and timestamps. On resume, the Orchestrator continues from the last valid phase and does not duplicate a live or completed model invocation. Changed inputs invalidate downstream artifacts.

## Skill Packaging

Create a new `multi-model-development` skill with progressive disclosure:

```text
multi-model-development/
├── SKILL.md
├── references/
│   ├── model-routing.md
│   └── review-rubric.md
└── scripts/
    └── run-claude-review.sh
```

The entrypoint contains only triggers, role boundaries, the state transition rules, approval gates, and links to conditional references. Detailed backend commands and review criteria stay outside the entrypoint.

Keep `claude-plan-review` temporarily as a compatibility entry for explicit legacy invocations and v1/v2/v3 plan-review language. It routes new multi-model requests to `multi-model-development` while retaining the old plan-only behavior when the user explicitly asks for a plan-only Claude review.

## Triggering

The new skill should trigger when the user requests a multi-model development workflow, assigns phase-specific models to planning, coding, fixing, or review, or asks for combinations involving GPT-5.6 Sol, Opus, or DeepSeek.

The description must state triggering conditions only. It must not summarize the workflow in enough detail that the agent can skip reading the Skill body.

## Behavioral Validation

Before changing the deployed Skill, run baseline scenarios without the new instructions and record failures. At minimum test:

1. The coding model tries to review and approve its own work.
2. The reviewer finds a blocker and the workflow stops without fixing it.
3. A requested model is unavailable and is silently substituted.
4. A second review is skipped after a material fix.
5. A reviewer expands scope or begins editing code.
6. An interrupted run starts a duplicate review rather than resuming.

After implementation, rerun the same scenarios with the new Skill and verify the role boundaries, repair loop, model disclosure, and stopping conditions.

## Success Criteria

- Planning, coding, fixing, and review run in their assigned phase contexts; review never reuses the coding/fixing conversation, even when both use GPT-5.6 Sol.
- Conditional Review 2 uses Opus 5 for cross-model validation when available.
- Actual model identities and fallbacks are visible in artifacts.
- Confirmed blocking issues are fixed automatically within scope and independently re-reviewed.
- One review is sufficient for clean work; qualifying issues deterministically trigger a second review.
- The workflow terminates after the second review and escalates unresolved blockers.
- Interrupted runs resume without duplicate model calls.
- The loaded Cindy Skill is updated through the existing `~/.agents/skills` source symlink.
