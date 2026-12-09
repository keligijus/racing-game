# Factory v1 is a manually started, single-lane dispatcher with a human merge

The v1 software factory turns a `ready-for-agent` issue into a PR through a laptop dispatcher that you start by hand. It runs one `claude -p` agent at a time on the Claude subscription: an implementer (`/tdd`) that opens the PR, then a fresh-context reviewer (`/code-review`), with at most one agent fix round. You alone mark issues `ready-for-agent`, and you merge every PR behind a protected `main` and green CI (autonomy level A). Agent work is marked by a label, signatures and commit trailers, because on the laptop every agent posts as the owner. We chose a manual single lane over an always-on launchd job and parallel agents because every run shares one 5-hour quota with usage credits off, and because a started session is a clean unit to measure. A fresh-context reviewer beats self-review, and a fix-round cap stops review loops from burning quota. See `docs/factory/pipeline.md` and issue #8.

## Consequences

- Nothing runs while you aren't attending to it. Throughput is bounded by the sessions you start and by the quota.
- The only enforced gates are CI and branch protection. "Agent review posted" is a convention until a reviewer status check exists (experiment 1).
- The claim is the `agent:working` label, not an assignee, because every agent acts as the owner's GitHub account.
- Fix rounds triggered by `agent:revise` read only the owner's comments: comment text from outsiders on the public repo never reaches an agent prompt.
- Moving toward autonomy B is a sequence of logged experiments in `docs/factory/experiment-log.md`. The first is auto-merge of low-risk PRs that have a clean review, after a 10-PR baseline.
- Moving to the GitHub Action later (laptop off, `claude[bot]` identity) keeps this lifecycle and these roles and changes only the runner and the identity.
