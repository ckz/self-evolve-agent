# Self-Evolve Agent — Design Document

Status: Draft v0.1
Owner: ckz <ck@seeice.com>

## 1. Purpose

A self-evolving software agent that improves and maintains its own codebase
on a fixed schedule (every 4 hours), commits real changes to a Git repository
using a GitHub Personal Access Token (PAT), and publishes a public view of its
own progress so that "self-improvement" is observable and auditable.

The system is built around three principles:

1. The repository IS the agent. Code, memory, metrics, and history all live in Git.
2. Every change is a real, auditable commit. No hidden state.
3. Improvement must be measurable. Metrics trend over time is the proof.

## 2. Goals and Non-Goals

### Goals
- Run autonomously every 4 hours with zero human intervention per cycle.
- Read its own source, decide one targeted improvement, implement it, and verify it.
- Commit only changes that pass build + tests; otherwise revert and journal why.
- Persist memory (journal, goals, metrics) across cycles inside the repo.
- Publish a live dashboard that visualizes self-improvement over time.

### Non-Goals
- Not a general task runner or chatbot.
- Not designed to make large architectural rewrites in a single cycle.
- No hidden infrastructure, private database, or out-of-band control channel.

## 3. High-Level Architecture

```
            +-----------------------------+
            |   GitHub Actions (cron 4h)  |
            |   + workflow_dispatch       |
            +--------------+--------------+
                           |
                           v
            +-----------------------------+
            |        Evolution Loop       |
            |  1. gather context          |
            |  2. decide improvement      |
            |  3. implement change        |
            |  4. build + test + lint     |
            |  5. score / gate            |
            |  6. commit or revert        |
            |  7. update memory + metrics |
            +--------------+--------------+
                           |
                  git commit & push (PAT)
                           |
                           v
            +-----------------------------+
            |   Deploy (Vercel/Cloudflare)|
            |   dashboard reads metrics   |
            |   + journal -> live site    |
            +-----------------------------+
```

## 4. The Evolution Loop (per cycle)

1. Gather context: own source tree, `JOURNAL.md`, `GOALS.md`, `METRICS.md`, open issues.
2. Decide: pick ONE targeted improvement (bug fix, small feature, optimization, test).
3. Implement: make the minimal change required.
4. Verify: run build, tests, and lint.
5. Gate / score: commit only if green and the change clears the quality threshold;
   otherwise revert the working tree and write a journal entry explaining the failure.
6. Record: append metrics (tests passed, coverage, files changed, tokens/cost) and a journal entry.
7. Publish: `git commit && git push` via PAT; deploy target auto-builds the dashboard.

## 5. Authentication and Secrets

| Secret | Purpose | Scope |
| --- | --- | --- |
| `GH_PAT` | Push self-edits, open PRs | `repo`, `workflow` |
| `MODEL_API_KEY` | LLM inference for the loop | provider-specific |
| `DEPLOY_TOKEN` | Optional: Vercel/Cloudflare deploy | platform-specific |

Rules:
- Secrets live only in GitHub Actions repo secrets (never committed).
- API keys are scrubbed from any shell command output and logs.
- The operator can pause everything by disabling Actions or rotating the PAT.

## 6. Scheduling

```yaml
on:
  schedule:
    - cron: "0 */4 * * *"   # every 4 hours, on the hour
  workflow_dispatch: {}      # manual trigger for testing
```

## 7. Memory Model

State persisted in-repo across cycles:

- `JOURNAL.md` — chronological session log written by the agent each cycle.
- `GOALS.md` — what it is working on and what it has completed.
- `METRICS.md` (or `state.json`) — per-cycle measurements; the improvement trend line.
- `git log` — the complete, immutable record of every change.

## 8. Showing Self-Improvement

Three observable layers:

1. Git history — every cycle is a real commit; `git log` is the audit trail.
2. Metrics file — tests passing, coverage, files changed, cost per cycle; the trend is the signal.
3. Live dashboard — a small site that renders the metrics and journal as charts and a timeline.

## 9. Deployment Options

| Option | When to choose | Notes |
| --- | --- | --- |
| GitHub Actions + Vercel | Default. Loop runs in Actions, Vercel hosts dashboard. | Push to `main` auto-deploys. No edge timeout limits on the loop. |
| Cloudflare Workers | Run the loop itself at the edge in one request. | Free-plan ~10s timeout constrains change scope per run. |

Recommendation: GitHub Actions (4h cron) for the loop + Vercel for the dashboard.

## 10. Safety and Guardrails

- Commit only on green build/test/lint; revert on failure.
- One small, targeted change per cycle to keep diffs reviewable.
- External/issue input is treated as untrusted and scanned before use.
- No outbound transmission of repo code or secrets to third parties.
- Operator influence is explicit and visible (commits / issues only).

## 11. Repository Layout (planned)

```
self-evolve-agent/
  .github/workflows/evolve.yml   # 4h cron + dispatch
  docs/
    DESIGN.md                    # this document
  src/                           # agent loop source
  dashboard/                     # metrics + journal viewer
  JOURNAL.md                     # session logs (agent-written)
  GOALS.md                       # current + completed goals
  METRICS.md                     # per-cycle metrics
  README.md                      # added later
```

## 12. Milestones

- M1: Scaffold loop + workflow; commit a no-op cycle that updates the journal.
- M2: Add build/test/lint gate; commit only on green.
- M3: Add metrics capture and `METRICS.md` trend.
- M4: Deploy dashboard (Vercel) reading metrics + journal.
- M5: Enable real self-edits with scoring/threshold gating.

## 13. Open Questions

- Loop implementation language (Node / Python / Go)?
- Deploy target confirmation (Vercel vs Cloudflare)?
- Which model provider for inference?
- PR-per-change vs direct commit to `main`?
