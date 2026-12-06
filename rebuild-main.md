# T3 Code fork: rebase the feature branches and rebuild main

Run by t3-worker (`scheduled-update-worker.md`) once a week, on Sundays at 20:00. It is the only machine that rebases
and pushes; the laptops only install what it pushed. Never open a pull request against
`pingdotgg/t3code`, never post to the discussion, never push to `upstream`.

Paths: fork checkout `~/code/t3dotgg/t3code`, kept on branch `main`. Remotes: `origin` is
`DIGIMONDO-GmbH/t3code`, `upstream` is `pingdotgg/t3code`.

Push as `jappyjan` over SSH: `git push git@github.com:DIGIMONDO-GmbH/t3code.git <refs>`
(use `--force-with-lease=<branch>:<expected sha>` for each force-pushed ref). On this host the
SSH key authenticates as `jappyjan` (`ssh -T git@github.com` says so). Do not push over HTTPS
with the `gh` token: it lacks the `workflow` scope, and GitHub rejects every push that brings in
upstream commits touching `.github/workflows/`.

The run has two phases. First each feature branch is rebased on its own, checked and pushed.
Only then is `main` rebuilt from the full stack. `main` always contains every active branch. If
any active branch cannot be rebased, checked or pushed, the run FAILS (see "Failing the run"):
it never leaves a feature out, never skips a branch that needs a failed one, and never pushes a
`main` that is missing a feature the previous `main` had.

## Branches

The fork consists of exactly these branches on `origin`: `main` (rebuilt from the table below),
`fork-tools` (these instructions and the build scripts) and the feature branches in the table.
Every other branch on `origin` is a short-lived work branch: an agent pushes it, its work lands in
one of the feature branches, and Jan deletes it. Never rebase, merge into `main` or delete a work
branch in this run; list the ones still on `origin` by name in the report.

In stack order. Each branch is rebased onto the branch before it (the first onto `upstream/main`).

| #   | Branch                     | Needs               | Status | What it is                                                                                                                                                                                       |
| --- | -------------------------- | ------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | `feat/pipelines`           | -                   | active | Pipelines. Proposed upstream in discussion `pingdotgg/t3code#26694`, so it must keep working on its own.                                                                                         |
| 2   | `feat/linear`              | pipelines           | active | Linear on upstream's Issues: project/milestone drill-down and Start chat / Run pipeline from an issue.                                                                                           |
| 3   | `feat/host-capacity`       | -                   | active | Host capacity: admits new turns only while the machine has headroom, and shows waiting turns as Queued. Upstream ships the memory and load warnings themselves (#44713, #44714).         |
| 4   | `feat/multi-repo-projects` | pipelines           | active | Multi-repo projects: upstream's open PR series #35921, #35923, #35924, #35925 (one commit each), their schema moved into `MultiRepoSchema.ts`, plus Pipelines glue and a desktop SSH-agent fix. |
| 5   | `feat/no-telemetry`        | -                   | active | Tracking-free fork: no product analytics, relay tracing or mobile crash reports, and builds without T3 Connect (relay, Clerk sign-in, hosted tracing). Machines connect over Tailscale. |

"Needs" lists the branches whose code it builds on. Every active branch is rebased onto the one
before it in this order anyway, so the whole stack stands or falls together.

A **parked** branch (none at the moment) is not rebased or merged at all; leave it exactly as it is and list it in the
report with its reason. Only Jan parks or unparks a branch, by editing this table.

### Fork points

Each branch's own commits start at its fork point, kept as the local ref
`refs/fork-base/<branch>` (for example `refs/fork-base/feat/linear`). It is the commit the
branch's own commits sit on: the tip of the branch it was last rebased onto. Never derive it from
`origin/<parent>`, which may already have moved. If a fork-point ref is missing, fail the run
(see "Failing the run"); do not guess.

## Checks

"Checks" means, in the checkout: `pnpm install --frozen-lockfile`, then
`pnpm exec vp run check:changed upstream/main`. Failures that need a browser the host lacks
(Playwright Chromium: `Executable doesn't exist at .../chromium_headless_shell-...`) are known and
unrelated. So is an `unused patches` failure that is not `ERR_PNPM_UNUSED_PATCH` (that step resolves
without the lockfile, so new registry releases can trip a peer-dependency check). Any other
failure counts.

`apps/server/src/provider/agentContextBudget.json` holds the measured size of the agent-facing
text. The fork adds MCP tools, so after a rebase it is often wrong; when
`AgentContextBudget.test.ts` fails, set the JSON to the measured values it prints.

## Steps

1. If the working tree has uncommitted changes, or the branch is not `main`, skip the rest of this
   file and say so in the report. Never stash, reset or discard work.
2. `git fetch --multiple upstream origin`. Agents land work by pushing feature branches to
   `origin`, so bring each local feature branch up to its `origin` copy: if the local branch does
   not exist yet, create it with `git branch <branch> origin/<branch>`; if it is an ancestor of
   `origin/<branch>`, `git branch -f <branch> origin/<branch>`. If a local branch has commits that
   `origin` lacks, fail the run (see "Failing the run"); never drop its commits.
3. Rebase each active branch, in table order. Keep a variable `base`, starting at `upstream/main`;
   it is always the tip of the previous branch in the table. For each active branch `B`:
   1. Note `old=$(git rev-parse B)` and `fork=$(git rev-parse refs/fork-base/B)`.
   2. If `B` already sits on `base` (`fork` equals `git rev-parse base`), it needs no rebase: it
      is fine as it is; set `base=B` and go on with the next branch. It still counts as checked
      if its tip is the one the last run checked; otherwise run the checks (3.4).
   3. `git rebase --onto base "$fork" B`. This replays only `B`'s own commits.
      Resolve conflicts so upstream's change and the feature both keep working; read the code
      around them. `git rebase --skip` drops a commit's work, so use it only for a commit you have
      verified is already fully contained (it became empty). Afterwards compare commit subjects
      (`diff <(git log --format=%s "$fork".."$old" | sort) <(git log --format=%s base..B | sort)`);
      only commits that were empty may be missing.
      If a conflict is beyond a confident fix, or the conflicts are so large that resolving them
      means rewriting the feature, `git rebase --abort` and fail the run (3.6).
   4. Run the checks on `B`. Fix failures caused by `B`'s code on `B`, matching the surrounding
      code, and commit them as `fix(<pipelines|linear|host-capacity|multi-repo>): build on latest
      upstream main`. Failures in an earlier branch's code mean that branch's fix is missing: fix
      it there, then rebase `B` again. If `B` cannot be made green, fail the run (3.6).
   5. `B` is done: `git update-ref refs/fork-base/B <tip of base>` (the commit you rebased onto),
      push it right away (`--force-with-lease=B:<sha of origin/B>`), and set `base=B`. If the
      lease is rejected, someone pushed to `B` meanwhile: do not force; reset `B` to `old`,
      restore `refs/fork-base/B` to `fork`, and fail the run (3.6) with that reason.
   6. Failing the run (also for the cases named above): `git checkout main`, `git branch -f B
      "$old"`, keep `refs/fork-base/B` at `fork`, and save the work as
      `refs/wip/<YYYY-MM-DD>/<B with / replaced by ->` (`git update-ref ... "$old"`; keep a partial
      port as `<same name>-rebase-attempt`). Stop right here: do not rebase later branches, do not
      push `main`, do not continue to step 4. Branches already pushed earlier in this run stay as
      they are. Then see "Failing the run".

   Pipelines also carries a fix for an upstream bug in Claude's background-task roster
   (`fix(claude): a finished background task no longer blocks the wake turn`, in
   `ClaudeAdapterV2.ts`). Without it a pipeline step cannot hand off while its wake turn runs.
   On a conflict, keep upstream's code and re-apply the two small edits from that commit; if
   upstream reworked the code, keep the commit's tests (`claude_background_task_wake/output.ts`
   and the "release a finished background task" adapter test) and make them pass. Once upstream
   fixes it, the rebase empties the commit; report that.

   Linear builds on upstream's Issues system (`packages/issue-tracker-linear`, `IssueService`, the
   Issues page and panel, the mobile Issues tab). It adds the project and milestone drill-down
   (`issues.browse`) and Start chat / Run pipeline from an issue, linking the new thread through
   upstream's issue link. On a conflict, keep upstream's Issues behaviour and re-apply those
   additions; never bring back a separate Linear page, route, tab, package or connection.

   No-telemetry switches data off at a few chokepoints instead of removing call sites:
   `AnalyticsService.ts` is a no-op with upstream's interface, `packages/shared/src/relayTracing.ts`
   `layer()` never exports, `crashReportingAvailable` in the mobile `observe.ts` is `false`, and
   `scripts/lib/public-config.ts` strips every Clerk, relay URL and hosted OTLP key from the build
   environment. On a conflict, take upstream's version and re-apply the chokepoint: if upstream
   changes the `AnalyticsService` interface, keep it a no-op with the new interface; if upstream
   adds a new outbound telemetry sink or a new Connect/tracing build key, switch it off the same
   way and say so in the report. The tests it changed assert that nothing is exported; keep them
   asserting that.

   Multi-repo carries upstream's open series #35921 → #35923 → #35924 → #35925 as cherry-picks
   (`-x`, so each commit names its upstream sha). Check each PR (`gh pr view <n> --repo
   pingdotgg/t3code --json state,mergedAt,headRefOid`). Once upstream `main` contains one, the
   rebase drops or empties that cherry-pick; if upstream changed it, prefer upstream's version and
   keep only the fork commits on top; report that it landed. When a landed PR adds numbered
   migrations, the fork's `MultiRepoSchema.ts` must yield to them: drop the fork's copy of that DDL
   in the same run so nothing creates the schema twice. While a PR is open and its head moved,
   mention it; do not port new commits automatically.
4. Rebuild `main` from the full stack.
   1. Make sure nobody committed to `main` directly: every commit in `origin/main` must be in
      `upstream/main`, a feature branch, or a ref you saved this run
      (`git log origin/main --not upstream/main <all feature branches> refs/wip/` prints nothing,
      where `refs/wip/` stands for the refs saved under it, e.g. `--glob=refs/wip/*`). If something
      shows up, stop and report it instead of overwriting it.
   2. The active branches form one stack, so `main` is the last of them:
      `git checkout main && git reset --hard <base>` (with `base` from step 3, the tip of the last
      branch in the table). If that equals `origin/main`, report "main unchanged" and stop here.
   3. Run the checks once more on `main` (skip this when `main` equals the last branch you just
      checked, which is the usual case).
   4. Push `main` with `--force-with-lease=main:<sha of origin/main>`. If the lease is rejected,
      fetch and report it; do not force.

   Note whether this run pushed a new `main` and its short SHA. Before pushing, check that every
   feature the previous `main` had is in the new one (`git log origin/main --not <new main>`
   shows nothing but rewritten branch commits). If not, that is a failure: do not push.

## Failing the run

A failed run is an error, not a degraded success. It leaves `origin/main` exactly as it was, so no
machine installs something with features missing. Skip the laptop installs and the host update
(`scheduled-update-worker.md` sections 3 and 4), and make the report's first line
`FAILED: <branch> <what failed>` followed by where the saved work is (the `refs/wip/...` ref) and
what a human or agent has to do next. Do not end the run as if it had succeeded.

## Schema rule

The Pipelines tables are created by `apps/server/src/persistence/PipelineSchema.ts`, outside the
numbered migrations. Never give them a numbered migration: the migrator would later treat an
upstream migration with the same id as already applied, and the app would refuse to start. The same
goes for the multi-repo tables and columns (`projection_projects.tracked_folders_json`,
`task_folders`): they live in the fork schema module
`apps/server/src/persistence/MultiRepoSchema.ts`, never in a numbered migration (upstream's series
ships them as 092/093). A `task_folders` table from the old #26254 port has another shape; the
module renames it to `task_folders_fork_v1` and never drops it.

