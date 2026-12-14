---
name: repo-recon
description: Read-only survey of the fermrad GitHub org and Ferm's Claude guide before proposing or building anything — loads context and stops; the local clone is never the source of truth. Ends by prescribing the fixed skill flow (/hest-agent, /run, /simplify, /code-review, /new-pr, /pr-preview) for the work that follows
argument-hint: [app/repo name or topic]
---

Run this recon BEFORE proposing solutions or writing code for any Ferm app. Local
folders (e.g. under `~/localprojects`) are often stale, and their names do not match
the repo names. GitHub (org `fermrad`) is the source of truth.

**Read-only by design.** Recon loads the guide, the real repo state and any
overlapping work — then reports and stops (see step 5). It does not begin the
work it surveys.

## 1. Refresh and read the Ferm Claude guide

```bash
git -C ~/repos/AI-tools checkout main && git -C ~/repos/AI-tools pull --ff-only
```

Then read (once per session):

- `~/repos/AI-tools/claude/rules/development-practices.md` — read library docs before use, code quality, security
- `~/repos/AI-tools/claude/CLAUDE.md.template` — PR rules that apply in all app repos (branch from `main` and target `main` — there is no `staging` branch; every PR = code + tests + docs)
- `~/repos/AI-tools/claude/rules/infrastructure.md` — only when the task touches servers, Docker, Caddy/Nginx, Terraform, or databases

## 2. Resolve the real repo

Never trust folder names — resolve via the remote:

```bash
git -C <folder> remote get-url origin
```

Known traps (verify, they can change): `ferm-tools` → `fermrad/project`,
`fermvault` → `fermrad/ferm-os`, `crm-fermrad` → `fermrad/crm`. Some org repos have
no local clone at all — never conclude something doesn't exist from the local disk.

## 3. Sync check on every relevant repo

```bash
git -C <folder> fetch origin
git -C <folder> status -sb
git -C <folder> log --oneline HEAD..origin/main      # commits you haven't seen (main is the only long-lived branch)
gh pr list -R fermrad/<repo> --state open
```

- Local behind origin → pull (or read the missing commits) before drawing any conclusion about the code.
- An open PR or branch may already implement what you are about to propose.

## 3b. What is NOT committed, pushed or deployed

Work in flight is invisible in `origin/main` and is the easiest thing to destroy
or duplicate. Establish it explicitly — and report it (step 5) **before** anything
new is started:

```bash
git -C <folder> status --porcelain                       # uncommitted changes in the working tree
git -C <folder> log --oneline @{upstream}..HEAD          # committed locally, NOT pushed
git -C <folder> branch -a --no-merged origin/main        # branches carrying unmerged work
gh pr list -R fermrad/<repo> --state open --json number,title,headRefName,isDraft
```

Then: **is `main` actually deployed?** Merged ≠ running. Compare the commit each
environment reports against `origin/main`:

```bash
gh api repos/fermrad/<repo>/commits/main --jq '.sha[:7]'  # what main is
curl -s https://<app>.ferm.dk/api/health                  # what prod actually runs
```

Or ask DevHub for all apps and environments at once (`get_overview` via the DevHub
MCP connector) — it holds both what CI *says* it deployed and what each app
*reports* running, so a mismatch shows up as drift.

Flag anything you find: uncommitted work someone may lose, a local commit never
pushed, a merged PR that never reached prod, or a feature living only on a branch.

## 4. Scan across the org

```bash
gh repo list fermrad --limit 100 --json name,description --jq '.[] | "\(.name)\t\(.description // "")"'
gh search code --owner fermrad "<keyword>"
```

Before building anything new, check whether it already exists in:

- `boilerplate` — standard app skeleton (Next.js, Prisma, SSO, deploy-ready)
- `lib` — shared libraries vendored into apps via sync scripts
- `AI-tools` — Claude conventions, skills, reusable workflows
- `infrastructure` — IaC, Caddy routing, DNS, deploys on the Hetzner servers
- `devhub` — feedback, issues, deploys and roadmap for all apps (also reachable via the DevHub MCP connector)

## 5. Report — and then STOP

**This skill is read-only. It never starts work.** Its whole job is to load
context and process so the next decision is well-informed — the decision itself
belongs to the user.

End with a short recon summary:

- **Which environment the work concerns — prod, staging or dev.** Never assume it.
  If the user hasn't said, **ask before anything is started**; the answer changes
  the blast radius, whether real data and users are involved, whether a deploy is
  a `push` or a manual `workflow_dispatch`, and which box you are touching. State
  the answer explicitly in the report so it is on the record.
- **Work in flight (from step 3b):** uncommitted changes, commits pushed but not
  merged, merged work not yet deployed, and features living only on a branch.
  Say plainly what is at risk of being lost, duplicated or overwritten.
- which repo(s) the task concerns, and local vs. origin state
- open PRs/issues/branches that overlap (someone may already be doing it)
- anything existing (`lib`, `boilerplate`, another app, an existing playbook or
  reference implementation) that already covers the need
- what you'd suggest doing next — as a **proposal**, not a plan you begin executing.
  Map the proposal onto the fixed skill flow (step 6): name which skill each
  suggested step will use, so the session that follows picks them up at the right
  times. Say for each suggested point **where it runs and on which model** — the
  laptop, or a queue on hesten, and `sonnet` unless the point earns `opus`/`fable`.

Then **hand back to the user and wait.** Do not create branches, edit files, open
PRs, or run migrations/deploys as part of recon — not even the "obvious first
step". Recon that slides into implementation defeats its purpose: the user loses
the review point that the recon exists to create.

## 6. The fixed skill flow — recon hands off to it, never around it

Recon is stage 1 of a fixed process. Once the user gives the go-ahead, the work
that follows uses the other skills at these points — invoke them, don't reimplement
what they do:

1. **Where the work runs — `/hest-agent`.** Settle this before anything is built;
   it is part of the proposal, not an afterthought. A point that is **decision-free
   and fully specified** belongs on **fermhest**, the house's own machine
   (`/hest-agent`): it survives the laptop closing, and several points queue behind
   each other. Keep on the laptop anything that needs a human mid-task, touches
   **prod data or prod keys** (hesten has neither, by design), or requires DevHub
   writes while it runs — hesten has no DevHub connection, so the bookkeeping is
   done from the laptop on the agent's report. One agent per repo working tree.

   **Name the model.** Agents run on `--model sonnet` by default; `opus` or `fable`
   only when the point touches the **access model**, a **schema with data loss**, or
   asks the agent to *decide* rather than build. The choice goes in the brief. It is
   a cost decision as much as a quality one: an agent point is by far the largest
   consumer of the weekly quota, so check the quota before proposing a queue of
   several points, and say in the report what the queue will cost.

   **Size decides the branch.** Since 06-11-2026, small points in `area51` and
   `project` do not get a branch each: they are collected on one *samling* branch
   (one PR, one CI run, one deploy) that is closed before each dispatch slot. A point
   that touches the access model, a schema or needs `opus` keeps its own branch.
   Hesten pushes as the GitHub App `ferm-hest` (03-11-2026); its agents still never
   open PRs — that checkpoint stays on the laptop.

2. **Build** — branch from `main`, develop, and verify the change in the running
   app with **`/run`** (tests passing is not the same as the app working).
   - **A change the user can see is tested in a real browser** (house rule
     06-11-2026): Playwright against the dev server, doing what the user does —
     click, save, reload. Screenshots at 1440×900 and 1280×800 with the menu
     open, before and after. The PR body carries a `Set i browser: …` line; without
     it the house merge loop (its `ui_testet` gate) will not merge the PR. Look at the screenshots yourself —
     an agent that writes "not seen" has not tested.
   - **Help follows the surface** (`project`, house rule 27-10-2026): a PR that
     changes a surface updates the help registry in the same PR and carries a
     `Hjælp: …` line (or `Hjælp: uændret, …` with the reason). `scripts/hjaelpe-vagt.mjs` checks it in CI.
3. **`/simplify`** — after any substantial change: reuse/simplification pass.
   Quality only; it does not hunt bugs.
4. **`/code-review`** — before every PR, on the staged diff. Scope it first: name
   the files and the concrete questions, one reviewer per PR — an unbounded
   "review the PR" is the single most expensive thing this flow can do. Add
   **`/security-review`** whenever the change touches auth, sessions, file
   handling/uploads, or API boundaries.
5. **`/new-pr`** — creates the PR to Ferm conventions (branch from `main`,
   code + tests + docs, title format). If the fix lives in code copied from
   `boilerplate`/`lib` or duplicated across apps: patch upstream first and sweep
   the other apps (`gh search code --owner fermrad`) in the same flow — a bug
   fixed in one app still exists in the others.
6. **`/pr-preview`** — see the branch live before merging. Never debug deploy or
   CI behavior with guess-commits on `main`; move to a branch with
   `workflow_dispatch` after two failed attempts and squash the result.

7. **Merge and release are two different gates.** Merged ≠ in prod (step 3b).
   Prod releases run in fixed slots, not on merge, and `project` and
   `teknisk-vand` need an explicit human approval for prod. The approval moves
   from the laptop to scheduled `udgiv-vaelg.yml`/`udgiv-efter.yml` workflows, approved with the
   `prod-ja` label from Jakob or Mads (S-1633, AI-tools #93 — check whether it is
   merged before relying on it). Prod **data** (seed/SQL that changes real rows)
   always needs the owner's explicit yes, per file. `devhub` is the exception:
   merge there deploys straight to prod.

Skipping a stage is the user's call to make, not a default. The recon report's
proposal (step 5) should already name which of these skills each suggested step
will use — and, for anything user-facing, that it will be browser-tested and
whether help changes.
