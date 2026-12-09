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
