# Research: where AFK agents run within the subscription

_Researched 2026-12-09. Versions: Claude Code 2.1.340 (local `claude --version`), anthropics/claude-code-action v1 (latest release tag), Anthropic Consumer Terms effective Oct 8, 2025, support.claude.com plan articles dated Oct 30, 2026._

## Question

Where and how can AFK Claude coding agents run, taking `ready-for-agent` issues to PRs and reviewing them, while staying inside the owner's existing Pro/Max subscription with no separate API billing? The laptop is fine for v1. The later target is running with the laptop off. All factory activity is public.

Options checked:

1. Local Claude Code on the laptop: `claude -p`, scripts/cron/launchd, `/loop`, Desktop scheduled tasks, background agents (`claude --bg`).
2. Claude Code cloud sessions: claude.ai/code, `claude --cloud`, cloud scheduled tasks (formerly "routines"), GitHub-event triggers.
3. The Claude Code GitHub Action with a subscription OAuth token (`claude setup-token`, `CLAUDE_CODE_OAUTH_TOKEN`).
4. A small VPS running Claude Code signed in with the subscription.

## TL;DR recommendation

- **All four are supported on a Pro/Max subscription.** Anthropic's docs explicitly offer subscription auth for each one: the long-lived token is "for CI pipelines and scripts", the GitHub Action has a `claude_code_oauth_token` input, and cloud sessions and scheduled tasks are listed for Pro and Max. The Consumer Terms ban "automated or non-human means" of access *except* "where we otherwise explicitly permit it". My reading is that these documented paths are that permission. They are limited to the owner's own, individual use, and the token must never be shared.
- **All four draw from one pool.** Claude, Claude Code, cloud sessions, scheduled tasks and Action runs all count against the same 5-hour and weekly limits. Running N agents in parallel burns quota about N times as fast. **Keep usage credits turned off.** They bill at API rates, which would break the "subscription only" constraint. With them off, work stops at the limit until the window resets.
- **v1 (laptop):** a local dispatcher script runs `claude -p` (or `claude --bg`) once per `ready-for-agent` issue, each in its own git worktree, using `gh` for GitHub. Trigger it with launchd or a self-paced `/loop`. This is the cheapest to iterate on, gives full local tooling, and keeps everything visible in agent view.
- **Laptop-off:** move to the **Claude Code GitHub Action with `CLAUDE_CODE_OAUTH_TOKEN`**. It is triggered by the `claude` label (`label_trigger`), `@claude` mentions, or cron. Comments and commits come from `claude[bot]` through the Claude GitHub App, which gives clearer public provenance. Actions minutes are an extra cost on GitHub's side. **Cloud scheduled tasks** are a credible zero-infrastructure alternative, but they are in research preview, and everything they do on GitHub "appears as you" (the owner). That blurs agent work and human work in a public showcase. A VPS works but is the most to operate, and it gives nothing the Action doesn't.

## Options compared

| Option | Allowed on subscription | Limits | Triggers | GitHub capabilities | Laptop-off path |
|---|---|---|---|---|---|
| 1. Local `claude -p` / `--bg` / `/loop` / Desktop tasks | Yes. Subscription login or `CLAUDE_CODE_OAUTH_TOKEN` (not in `--bare` mode) | Shared 5h + weekly pool. Each background session uses quota on its own. `/loop` tasks expire after 30 days. Desktop tasks skip runs while the machine sleeps | Script/cron/launchd (your own), `/loop` (1 min minimum), Desktop schedule (1 h in the forms) | Whatever your local `gh`/git identity can do: branches, PRs, comments, reviews. Shows as the owner | None. Needs the machine on |
| 2. Cloud sessions + cloud scheduled tasks | Yes. "available on Pro, Max, Ultra, and Team plans" | Shared pool. Hourly caps: 100 scheduled runs/h per account, 30 run-now/API fires/h per task, per-task and per-account GitHub-event caps. Research preview | Schedule (1 h minimum), API POST with bearer token, GitHub events (PR, issue incl. `labeled`, release), manual | Clones and pushes `claude/`-prefixed branches, opens PRs, replies to review threads. **Acts as your GitHub user** | Native: runs on Anthropic infrastructure |
| 3. GitHub Action + `CLAUDE_CODE_OAUTH_TOKEN` | Yes. Documented subscription option (Pro, Max, Ultra, Team, Enterprise) | Shared pool, plus GitHub Actions minutes. Token lasts one year. Scheduled workflows are disabled after 60 days without repo activity (public repos) | `@claude` mention, `label_trigger` (default `claude`), `assignee_trigger`, any GitHub event with `prompt`, cron, `workflow_dispatch` | Pushes to its own branch or the PR branch. Comments as `claude[bot]`. Inline review comments through MCP. Doesn't open PRs by default (gives a pre-filled link). Never merges | Native: runs on GitHub runners |
| 4. VPS with Claude Code | Yes, for your own unmodified binary and your own subscription | Shared pool. A stored login expires and must be renewed (use doesn't extend it). The 1-year token is the alternative | Same as option 1 (cron/systemd/`/loop`) | Same as option 1, with whatever `gh` identity you install on the box | Yes, but you run the server |

## 1. Local Claude Code on the laptop

**Allowed.** Claude Code's terms for Free/Pro/Max users are the Consumer Terms ([legal-and-compliance](https://code.claude.com/docs/en/legal-and-compliance)). The Consumer Terms forbid "to access the Services through automated or non-human means, whether through a bot, script, or otherwise", prefixed with "Except when you are accessing our Services via an Anthropic API Key or where we otherwise explicitly permit it" ([consumer-terms](https://www.anthropic.com/legal/consumer-terms), Section 3). Claude Code's docs explicitly permit scripted subscription use. `CLAUDE_CODE_OAUTH_TOKEN`: "Use this for CI pipelines and scripts where browser login isn't available" ([authentication](https://code.claude.com/docs/en/authentication)). The scheduling docs ship `/loop` and Desktop scheduled tasks as features. OAuth "is designed to support ordinary use of Claude Code and other native Anthropic applications", and "Advertised usage limits for Pro, Max, and Ultra plans assume ordinary, individual usage of Claude Code and the Agent SDK" ([legal-and-compliance](https://code.claude.com/docs/en/legal-and-compliance)). "Ordinary, individual" is not defined in numbers (see Open questions).

**Pieces available:**
- **`claude -p` (print/headless).** Non-interactive. The docs call it "the Agent SDK via the CLI". It exits non-zero on failure and supports `--output-format json` and `--json-schema` ([headless](https://code.claude.com/docs/en/headless)). For unattended runs: `--permission-mode auto --permission-prompts none` ("Pass `--permission-prompts none` when nobody is available to answer permission prompts, for example in a scheduled job"), or `--allowedTools` allowlists ([headless](https://code.claude.com/docs/en/headless)). **Do not use `--bare`** on a subscription: "Bare mode does not read `CLAUDE_CODE_OAUTH_TOKEN`" and "never reads OAuth credentials" ([authentication](https://code.claude.com/docs/en/authentication), [headless](https://code.claude.com/docs/en/headless); also local `claude --help`, 2.1.340).
- **Background agents (`claude --bg`, `claude agents`).** A supervisor process keeps sessions running after the terminal closes. "Sessions are also preserved when your machine sleeps", but "Shutting down or restarting your machine stops running background sessions" ([agent-view](https://code.claude.com/docs/en/agent-view)). "Each session uses your subscription quota independently". "running ten agents in parallel uses quota roughly ten times as fast" ([agent-view](https://code.claude.com/docs/en/agent-view)). Since v2.1.198, "A background session that isolated its work in a worktree commits, pushes its own isolated branch, never `main` or `master`, and opens a draft pull request when it finishes" ([agent-view](https://code.claude.com/docs/en/agent-view), version history). From a script, `--bg` fails with `Workspace not trusted` unless the folder was trusted interactively first (same page, v2.1.281). `--bg` can't be combined with `-p` (local `claude --help`).
- **`/loop`.** Session-scoped. "Tasks only fire while Claude Code is running and idle". Minimum interval 1 minute. Up to 50 tasks per session. "Recurring tasks automatically expire 30 days after creation". Backgrounding the session carries `/loop` tasks over to a background session ([scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks)).
- **Desktop scheduled tasks.** "only fires while the app is open and your computer is awake". A sleep-through run is skipped, and one catch-up run happens on wake. A worktree can be set per task. Each task has its own permission mode ([desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks)).
- **cron/launchd.** Not an Anthropic feature. It just invokes `claude -p`. On macOS, credentials live in the Keychain, falling back to `~/.claude/.credentials.json` "when the Keychain rejects the write, such as when it's locked in an SSH session" ([authentication](https://code.claude.com/docs/en/authentication)). Whether a launchd agent can read the Keychain login is **unverified**. Exporting `CLAUDE_CODE_OAUTH_TOKEN` in the job sidesteps the question.

**Limits.** "Pro and Max plans have a five-hour session limit and a weekly limit". "all activity in both tools counts against the same limits". At the limit Claude Code "may keep working briefly so it can finish the step in progress" ("Usage limit reached · wrapping up"). Without credits you wait for reset ([support 11145838](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan)). Max gives "five times the Pro plan's usage every five hours and every week" at $100/month, plus "a separate weekly limit for Fable" ([support 11049741](https://support.claude.com/en/articles/11049741-what-is-the-max-plan)). Usage credits "are billed at standard API rates" and "apply to both Claude conversations and Claude Code terminal usage" ([support 12429409](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans)). Leave them off for this project. `/status` shows remaining allocation ([support 11145838](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan)).

**GitHub.** Whatever the local `gh` login allows: push branches, `gh pr create`, `gh pr review`, comments. Everything shows as the owner's GitHub account unless a separate bot account or App token is configured (my inference; not covered by Anthropic docs).

**Laptop-off.** None. Every local mechanism needs the machine on, and background sessions stop on shutdown.

## 2. Claude Code cloud sessions and cloud scheduled tasks

**Allowed.** "Cloud sessions are available on Pro, Max, Ultra, and Team plans". "It counts toward your plan's usage limits alongside the rest of your Claude and Claude Code usage, and there's no separate charge for the cloud VM" ([claude-code-on-the-web](https://code.claude.com/docs/en/claude-code-on-the-web)). "Scheduled tasks are available on Pro, Max, Ultra, Team, and Enterprise plans". They "are in research preview … behavior, limits, and API surface may change" ([routines](https://code.claude.com/docs/en/routines)). "Cloud sessions always use your subscription credentials" ([authentication](https://code.claude.com/docs/en/authentication)).

**Limits.** "Scheduled tasks draw down subscription usage the same way interactive sessions do." Hourly caps: 100 scheduled runs/hour per account; 30/hour per task for Run now + API fires + re-runs; "GitHub webhook events are subject to per-task and per-account hourly caps. Events beyond the limit are dropped". "None of these hourly limits has overage." At the subscription limit, "Without usage credits, additional runs are rejected until your usage window resets" ([routines](https://code.claude.com/docs/en/routines)). A run can be skipped because "You were at the limit for tasks Claude can work on at the same time". The number is not documented (**unverified**) ([routines](https://code.claude.com/docs/en/routines)). "cloud sessions share rate limits with all other Claude and Claude Code usage" ([claude-code-on-the-web](https://code.claude.com/docs/en/claude-code-on-the-web)). Cloud sessions "stop after a period of inactivity" (same page).

**Triggers.**
- Manual: claude.ai/code, mobile, or `claude --cloud "<task>"` from the terminal. That clones the GitHub remote at the current branch, so push first ([claude-code-on-the-web](https://code.claude.com/docs/en/claude-code-on-the-web); local `claude --help`).
- Schedule: preset or cron. "Expressions that run more often than once per hour are rejected".
- API: POST to the task's `/fire` endpoint with a bearer token. Fire text arrives wrapped as untrusted data. The endpoint is a beta header.
- GitHub event: pull request, issue ("opened, edited, closed, reopened, labeled, assigned…"), and release events. PR filters cover author, title, body, branches, labels, draft and merged. The page documents no issue filters (**unverified** whether issues can be filtered by label). Requires the Claude GitHub App on the repo. "Claude Code doesn't reuse sessions across events" ([routines](https://code.claude.com/docs/en/routines)).
- Create with `/schedule` in the CLI (needs a claude.ai subscription login) or at claude.ai/code/routines ([routines](https://code.claude.com/docs/en/routines)).

**GitHub capabilities and identity.** "Claude pushes its work to a branch prefixed with `claude/` unless your prompt directs it to push to another branch". Branch protection is the control ([routines](https://code.claude.com/docs/en/routines)). "Anything a scheduled task does through your connected GitHub identity or connectors appears as you. Commits and pull requests carry your GitHub user" ([routines](https://code.claude.com/docs/en/routines)). GitHub credentials "never enter a session's VM". A proxy attaches them server-side ([claude-code-on-the-web](https://code.claude.com/docs/en/claude-code-on-the-web)). Auto-fix watches a PR for CI failures and review comments and pushes fixes. Its replies "are posted using your GitHub account … labeled as coming from Claude Code" (same page). Runs start in auto mode and can stall on a permission prompt after repeated blocks ([routines](https://code.claude.com/docs/en/routines)).

**Laptop-off.** Native: "they keep working when your laptop is closed" ([routines](https://code.claude.com/docs/en/routines)). Self-hosted environments (running cloud sessions on your own box) are "public beta on Team and Enterprise plans" only, so they don't apply to Pro/Max ([self-hosted-environments](https://code.claude.com/docs/en/self-hosted-environments)).

## 3. Claude Code GitHub Action with a subscription OAuth token

**Allowed.** "`CLAUDE_CODE_OAUTH_TOKEN`: an OAuth token that authenticates with your Claude subscription, available on Pro, Max, Ultra, Team, and Enterprise plans. Generate one by running `claude setup-token` locally." "If you authenticate with an OAuth token, runs use your Claude subscription instead of API billing" ([github-actions](https://code.claude.com/docs/en/github-actions)). `/install-github-app` offers "creating a long-lived token with your Claude subscription" as a setup choice (same page). The token is "a one-year OAuth token". It "can't establish Remote Control sessions or fetch claude.ai connectors" ([authentication](https://code.claude.com/docs/en/authentication)). Local help: "setup-token  Set up a long-lived authentication token (requires Claude subscription)" (local `claude --help`, 2.1.340). Sharing caveat: "an OAuth token is tied to the subscription of the person who ran `claude setup-token`". For shared org secrets the docs recommend an API key instead ([github-actions](https://code.claude.com/docs/en/github-actions)). The Consumer Terms also say "You may not share your Account login information … or Account credentials with anyone else" ([consumer-terms](https://www.anthropic.com/legal/consumer-terms)). Keep it a repository secret on the owner's own repo.

**Limits.** Subscription pool as above, plus "GitHub Actions minutes" ([github-actions](https://code.claude.com/docs/en/github-actions)). Cost controls: `--max-turns` in `claude_args`, workflow timeouts, and GitHub concurrency groups (same page). Public repos: "GitHub runs scheduled workflows only from the default branch and, in public repositories, disables the schedule after 60 days without repository activity" (same page). Whether Actions minutes are free for public repos is a GitHub billing question outside this research's sources (**unverified**).

**Triggers.**
- Interactive mode (no `prompt` input): "the trigger phrase, `@claude` by default, in an issue or pull request comment, in a pull request review, or in the body or title of a newly opened issue".
- Automation mode (`prompt` set): "runs without waiting for a mention", on "any GitHub event, including a cron schedule" ([github-actions](https://code.claude.com/docs/en/github-actions)).
- `action.yml` inputs: `trigger_phrase` (default `@claude`), `label_trigger` ("The label that triggers the action", default `claude`), and `assignee_trigger` ([action.yml](https://github.com/anthropics/claude-code-action/blob/main/action.yml)).
- Gatekeeping: "the triggering user must have write access to the repository", and bot actors are rejected unless listed in `allowed_bots` ([github-actions](https://code.claude.com/docs/en/github-actions)). On a public repo, outsiders can't trigger runs by default.

**GitHub capabilities and token model.**
- With no `github_token` input, the action authenticates as the Claude GitHub App. It needs Contents, Issues and Pull requests read/write. The App's full permission set is larger ([github-actions](https://code.claude.com/docs/en/github-actions)). "The GitHub app receives only a short-lived token scoped specifically to the repository" ([security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)). Comments "appear as claude[bot]" ([faq.md](https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md)).
- Branches: "Claude doesn't create PRs by default. Instead, it pushes commits to a branch and provides a link to a pre-filled PR submission page". "Never push to branches other than where it was invoked". "It does not merge branches, rebase, force push" ([faq.md](https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md)). Branch names default to `claude/` + entity + number + timestamp (`branch_prefix`, `branch_name_template` in [action.yml](https://github.com/anthropics/claude-code-action/blob/main/action.yml)).
- Reviews: the code-review plugin posts inline comments through `mcp__github_inline_comment__create_inline_comment` ([github-actions](https://code.claude.com/docs/en/github-actions)). Signed commits are available with `use_commit_signing` ([security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)).
- CI: pushes made as the App do trigger CI. Pushes made with the default `GITHUB_TOKEN` don't ([github-actions](https://code.claude.com/docs/en/github-actions), Troubleshooting).
- Whether the agent can open the PR itself (for example, by allowing `Bash(gh pr create *)` in `claude_args` with the App token) is not documented as a supported pattern (**unverified**). The docs' headline says the action can "turn issues into pull requests".
- Public-repo hardening: "Beware of potential hidden markdown when tagging Claude on untrusted content". Use `include_comments_by_actor` to allowlist comment authors. "auto mode … is a review, not a boundary". On public repositories, GitHub withholds secrets from fork-PR runs ([security.md](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md), [github-actions](https://code.claude.com/docs/en/github-actions)).

**Laptop-off.** Native. Runs on GitHub-hosted runners.

## 4. A small VPS running Claude Code with the subscription

**Allowed.** The legal page's restrictions target third-party products that intermediate other people's credentials. It then says: "Nor does it prevent an end user from signing in to the unmodified Claude Code binary with their own Claude subscription, including where a platform hosts Claude Code" ([legal-and-compliance](https://code.claude.com/docs/en/legal-and-compliance)). A VPS running the owner's own Claude Code for the owner's own repo fits that. Same "ordinary, individual usage" caveat as option 1.

**Auth on a headless box.**
- `claude auth login` over SSH: "If the browser doesn't open automatically, press `c` to copy the login URL… paste it into the terminal at the `Paste code here if prompted` prompt". On Linux, credentials go to `~/.claude/.credentials.json` (mode 0600). "Using Claude Code doesn't extend the login". Check the end date with `claude auth status --text` ([authentication](https://code.claude.com/docs/en/authentication)).
- Alternatively, set `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` (one year).
- A stored login that expires stalls unattended runs: "A background session in agent view stops making progress if you have no other saved credential" (same page).

**Limits, triggers, GitHub.** Same as option 1: shared pool, triggered by systemd/cron or a long-lived `claude --bg` with a self-paced `/loop`, with GitHub access through whatever `gh` credential you put on the box. Remote Control lets you drive an always-on machine from a phone or browser on Pro/Max ([self-hosted-environments](https://code.claude.com/docs/en/self-hosted-environments)). It needs a `/login` credential, not the setup-token ([authentication](https://code.claude.com/docs/en/authentication)).

**Laptop-off.** Yes, at the cost of server operations, patching, secrets on a box, and login renewal. It adds nothing the GitHub Action doesn't already give, except local state between runs and no Actions minutes.

## Recommendation for factory v1 (laptop run is acceptable)

1. Write a small dispatcher script (in the repo) that:
   - lists `ready-for-agent` issues with `gh issue list --label ready-for-agent`;
   - claims each one (swaps the label or self-assigns);
   - creates a worktree per issue;
   - runs `claude -p "/<implement-skill> <issue>" --permission-mode auto --permission-prompts none --output-format json`, then pushes the branch and opens the PR with `gh pr create`. `--max-budget-usd` caps API spend, and whether it means anything on a subscription is unverified. Bound each run in the skill instead, plus an OS-level timeout.
   - A second pass reviews open agent PRs with the existing `code-review` skill and posts the review as a comment.
2. Trigger it with launchd (`StartInterval`) or one pinned `claude --bg` session running a self-paced `/loop`. Export `CLAUDE_CODE_OAUTH_TOKEN` in the job so Keychain access isn't an issue. Don't pass `--bare`.
3. Keep concurrency at 1–2 agents. Watch `/status`. Keep usage credits **off**, so hitting the limit means waiting, not paying.
4. GitHub identity: everything posts as the owner unless you add a bot account. For a public showcase, label agent PRs and comments clearly in their text. Revisit when moving to option 3, which gives `claude[bot]` for free.
5. Keep the prompts and skills in the repo, not in the script, so the same skill later runs unchanged as the Action's `prompt` (e.g. `/implement-issue`). Then moving to laptop-off is a trigger swap, not a rewrite.

## Path to laptop-off

1. **GitHub Action (recommended next step).**
   - Run `claude setup-token` and store the result as the `CLAUDE_CODE_OAUTH_TOKEN` repo secret. Install the Claude GitHub App.
   - Add two workflows: (a) implementer, on `issues: [labeled]` with `label_trigger: ready-for-agent` (or an automation-mode `prompt` gated on the label), using a concurrency group of 1; (b) reviewer, on `pull_request` with the code-review plugin and `--comment`.
   - Keep branch protection on `main` and the human merge. Set `include_comments_by_actor` to the owner.
   - Open item: how the implementer opens the PR itself rather than posting a link (see Open questions).
2. **Cloud scheduled tasks (alternative).**
   - One task with a GitHub "Issue labeled" trigger, plus one with a "Pull request opened" trigger for review. No YAML and no Actions minutes.
   - Downsides: research preview, actions appear as the owner's GitHub user, hourly event caps drop excess events, and issue-label filtering isn't documented.
   - Good for a quick experiment. Less good as the showcase's main path.
3. **VPS.** Only if the Action's per-run cold start or minutes become a problem. Auth via setup-token, systemd timer, same dispatcher script as v1.

## Open questions

- **What counts as "ordinary, individual usage"?** The legal page ties advertised limits to it but gives no numbers. A steady AFK factory on one account is individual, but whether high-duty-cycle automation could ever be judged non-ordinary is not stated. Mitigation: low concurrency, stay within plan limits, no credits.
- **Auto mode on Pro/Max for `-p` runs.** Whether `--permission-mode auto` is available on Pro and Max in headless and Action runs was not checked. The docs mention it can be "unavailable" when an organization turns it off or a model doesn't support it ([routines](https://code.claude.com/docs/en/routines)).
- **Concurrent cloud-task limit.** "the limit for tasks Claude can work on at the same time" has no documented number.
- **Issue-event filters for cloud tasks.** Only PR filters are documented. Can an issue trigger be restricted to one label?
- **PR creation from the Action.** By default it pushes a branch and links a pre-filled PR page. Allowing `gh pr create` with the App token looks plausible, but no doc covers it.
- **launchd + Keychain.** Whether a launchd user agent can read the Claude Code Keychain login is unverified. Use the env token.
- **Pro vs Max sizing.** No help-center article gives prompt or token counts per window, so how many issues per 5-hour window a Pro or Max plan sustains must be measured.
- **GitHub Actions minutes on public repos.** This is GitHub billing, outside the sources used here.

## Sources

- Local `claude --help`, `claude setup-token --help`, `claude agents --help`, `claude auth --help`, Claude Code 2.1.340
- https://code.claude.com/docs/en/legal-and-compliance
- https://code.claude.com/docs/en/authentication
- https://code.claude.com/docs/en/headless
- https://code.claude.com/docs/en/agent-view
- https://code.claude.com/docs/en/scheduled-tasks
- https://code.claude.com/docs/en/desktop-scheduled-tasks
- https://code.claude.com/docs/en/claude-code-on-the-web
- https://code.claude.com/docs/en/routines
- https://code.claude.com/docs/en/self-hosted-environments
- https://code.claude.com/docs/en/github-actions
- https://code.claude.com/docs/en/agent-sdk/overview
- https://github.com/anthropics/claude-code-action/blob/main/action.yml
- https://github.com/anthropics/claude-code-action/blob/main/docs/security.md
- https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md
- https://www.anthropic.com/legal/consumer-terms
- https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan
- https://support.claude.com/en/articles/11049741-what-is-the-max-plan
- https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans
