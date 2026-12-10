# Factory experiment log

A dated record of what the factory taught us. Every loosening of a gate is an experiment: write the entry **before** the change, and fill in Result and Decision when the window closes. Session summaries and other learnings go here too. Current process: [pipeline](pipeline.md).

## Entry shape

```markdown
## YYYY-MM-DD: <title>

- **Hypothesis:**
- **Change:** <the gate loosened, or "none (measurement)">
- **Success criterion:** <fixed before the run>
- **Window:** <how many PRs or sessions>
- **Result:**
- **Decision:** keep / revert / adjust, and why
```

---

## Entry 0 (pending): Throughput baseline at autonomy A

- **Hypothesis:** none; this sets the yardstick.
- **Change:** none (measurement).
- **Success criterion:** n/a.
- **Window:** the first 10 merged agent PRs, and at least one session that runs until it stops on quota.
- **Result:** issues completed per 5-hour window; tokens and wall time per issue; merged-clean rate; your commits per PR.
- **Decision:** n/a

## Entry 1 (planned): Clean review → auto-merge for low-risk PRs

Starts only after Entry 0's window closes.

- **Hypothesis:** for low-risk PRs, a clean agent review plus green CI is as good as your pre-merge read.
- **Change:** the reviewer publishes its verdict as a status check (`agent-review: pass|blockers`). PRs with CI green, `pass`, no changes under `src/engine/` and a diff under about 200 lines merge themselves. You read them after merge.
- **Success criterion:** at most 1 of the next 10 auto-merged PRs needs a follow-up fix from you.
- **Window:** 10 auto-merged PRs.
- **Result:**
- **Decision:** keep, or revert to A and log why.

## 2026-12-10: Headless auto mode works on the subscription

- **Hypothesis:** `claude -p --permission-mode auto --permission-prompts none` runs an implementer-style task unattended on the subscription.
- **Change:** none (measurement): a smoke test ([issue](https://github.com/keligijus/racing-game/issues/9)) in a fresh worktree: write a file, `npm init`/`npm --version`, `git commit`, `git push`, `gh pr create --draft`.
- **Success criterion:** every step succeeds with no stall or denial.
- **Window:** two runs, one with the keychain login and one with `CLAUDE_CODE_OAUTH_TOKEN` (Claude Code 2.1.340).
- **Result:** both passed: 6 turns, about 20 s wall time, `permission_denials: []`, exit 0. The notional `total_cost_usd` was $0.17 to $0.25 for this tiny task, mostly from cache reads (about 145K to 186K tokens). Token auth reports `credential_expires_at: null`; keychain auth reports a date. Without `< /dev/null`, `-p` waits 3 s for stdin and prints a warning. The implementer agent added its own `Co-Authored-By` trailer and a PR footer unprompted, so the implementer prompt must pin the exact trailer and footer format. Not observed: a denial (a probe to force-push `main` was blocked by the driving session's own classifier) and a usage-limit stop.
- **Decision:** keep auto mode; no allowlist fallback. Capture the quota-stop shape the first time a session hits it.
