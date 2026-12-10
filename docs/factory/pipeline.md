# Factory pipeline (v1)

The living description of how a specified issue becomes a merged PR. It changes only through an entry in the [experiment log](experiment-log.md) or a new ADR. Decided in [Factory v1 pipeline: issue to merged PR](https://github.com/keligijus/racing-game/issues/8); rationale in [ADR 0004](../adr/0004-factory-v1-manual-single-lane-human-merge.md).

**Autonomy level: A.** You make the product and design decisions and merge every PR. Agents implement and review.

## Issue lifecycle

| State (label) | Entered by | Meaning |
|---|---|---|
| `needs-triage` | anyone filing | Not specified yet. |
| `ready-for-agent` | **you only** | Fully specified, so an AFK agent may take it. This is your product/design approval point. |
| `agent:working` | dispatcher (removes `ready-for-agent`) | An implementer run is in flight. This label is the claim: every agent posts as you, so assignees mean nothing. |
| PR open with `Closes #n` | implementer | Done from the agent's side. The issue closes when you merge. |
| `agent:stuck` | implementer or dispatcher, with a comment giving the reason | Failure, timeout, quota or blockers left after the fix round. You re-spec it back to `ready-for-agent` or move it to `ready-for-human`. |

`ready-for-human` and `wontfix` keep their triage meanings ([triage labels](../agents/triage-labels.md)). Only collaborators can apply labels, so outsiders can't put work into the queue.

## Agent roles

Each role is a separate `claude -p` run with fresh context, in its own git worktree, on the subscription (`CLAUDE_CODE_OAUTH_TOKEN`, never `--bare`). See [AFK agent hosting](../research/afk-agent-hosting.md).

- **Implementer:** triggered by `ready-for-agent`. Works the issue test-first (`/tdd`), pushes a branch and opens the PR (`Closes #n`, the `agent-authored` label, signature and run footer).
- **Reviewer:** triggered by a new or updated agent PR. Runs `/code-review` against the PR base and the originating issue (Standards and Spec) and posts the result as a PR review.
- **Fix round:** when the reviewer reports blockers, the implementer runs again on the same branch to address them. Agent fix rounds are capped at **one**: if blockers are still there after it, the PR goes to `agent:stuck`.
- **Your revisions:** add review comments and the PR label `agent:revise`. The next dispatcher tick runs a fix round that reads **only your comments** (the prompt-injection boundary on a public repo), pushes, removes the label, and the reviewer runs again. These rounds don't count against the cap. Small fixes you can push yourself; they count in the "your commits" metric.
- **No triager agent** in v1: triage and specs are yours.

## Dispatcher

`scripts/factory/dispatch` (to be built):

- **Started by hand**, as a foreground loop. There's no launchd in v1. One started session is the natural unit for the experiment log.
- **Single lane:** concurrency is 1, because every run shares the subscription's 5-hour and weekly quota. Usage credits stay **off**.
- **Queue order:** pending reviews, then agent fix rounds, then `agent:revise`, then new `ready-for-agent` issues, oldest first. When the queue is empty it polls every 10 minutes.
- **Bounds per run:** an OS-level timeout (about 45 min for the implementer, about 15 for the reviewer) plus `--max-turns`. A run that hits either bound goes to `agent:stuck`.
- **Quota:** when a run hits the usage limit, the dispatcher marks the in-flight item `agent:stuck` (reason: quota), writes the session summary and exits.
- **Permissions:** `--permission-mode auto --permission-prompts none`, confirmed headless on the subscription with `CLAUDE_CODE_OAUTH_TOKEN` ([smoke test](https://github.com/keligijus/racing-game/issues/9)). No `--allowedTools` allowlist is needed. Run with `< /dev/null`, or `-p` waits 3 s for stdin.
- **Token:** made with `claude setup-token`, kept at `~/.config/racing-factory/oauth-token` (mode 600, outside the repo), and passed as `CLAUDE_CODE_OAUTH_TOKEN` for each run.
- **Reading a run's result:** `is_error`, `subtype`, `terminal_reason`, `api_error_status` and `permission_denials` give the outcome; `num_turns`, `duration_ms`, `usage.*` and `total_cost_usd` feed the run footer. The usage-limit shape is still unobserved: treat a non-zero exit, `is_error: true` or a non-null `api_error_status` mentioning a rate or usage limit as `agent:stuck` (quota), and pin it down in the experiment log the first time it happens.

## Quality gates

1. **Protected `main`:** PR only, no direct pushes, the rules apply to admins too (agents push as you), squash merge.
2. **CI green** (GitHub Actions; no Claude quota): `tsc --noEmit`, lint, `vitest run`, `vite build`. The list grows with the test strategy (e2e, coarse screenshots).
3. **Agent review posted**: a convention, checked in the PR template. GitHub can't count an approval from your own identity.
4. **You merge:** the only human approval point per PR.

## Provenance

Every agent posts as the owner's GitHub account, so agent work is marked in text:

- the `agent-authored` label on every agent PR;
- every agent PR body, review and comment opens with `🤖 **Implementer agent**` / `🤖 **Reviewer agent**` and ends with a run footer (role, session link, duration, turns, tokens);
- commit trailers `Co-Authored-By: Claude …` and `Agent-Role: implementer|reviewer`;
- your own words stay unsigned.

A real bot identity (`claude[bot]`) comes with the move to the GitHub Action, which is out of scope for v1.

## Observation

- **Per run:** taken from `--output-format json`: role, issue/PR, start time, wall time, turns, input/output tokens, `total_cost_usd` (a **notional** API-equivalent figure; the subscription bills nothing per call), and the outcome (`pr-opened`, `review-posted:pass|blockers`, `fixed`, `stuck:<reason>`). Appended to the local, gitignored `factory/runs.jsonl`, and shown publicly in the run footer.
- **Per PR**, recorded when it closes: `merged-clean`, `merged-after-fix`, `merged-after-human-edit` or `closed`, plus the number of your commits on it.
- **Per session:** the dispatcher prints a summary (issues done, runs, tokens, wall time, whether it stopped on quota). That becomes a dated entry in the [experiment log](experiment-log.md), committed through a normal PR.
- The quota window can't be read from a script, so throughput is measured as issues completed before a session stopped on quota, with start and end times.
