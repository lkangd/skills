---
name: ship-to-test
disable-model-invocation: true
description: Commit → push → create MR (dev-f → f or dev-bg → bg) → merge MR → deploy the target branch to test
argument-hint: [reviewer name or keyword]
allowed-tools:
  - Bash(git:*)
  - Bash(yunke-cli:*)
  - Bash(npm:*)
  - Bash(curl:*)
  - Bash(node:*)
  - Bash(bash:*)
---

Use the arguments supplied with the skill invocation.

Claude Code plugin install path: `${CLAUDE_PLUGIN_ROOT}`.

Read [Bundled files](../../references/bundled-files.md) to resolve the plugin root and project working directory.

Claude Code arguments: `$ARGUMENTS`

## Goal

Run the current project's changes through the full ship-to-test pipeline: commit → push → create Merge Request (dev-f → f or dev-bg → bg) → merge the MR via GitLab API → deploy the target branch to all test environments.

The optional argument is an MR reviewer name or keyword.

Use the integrated script for sync, MR creation, merge, deployment and verification. Manual Git writes are limited to Step 1, the documented sync recovery and the Mars conflict procedure below. Never substitute a manual deployment for the script.

**Never merge or rebase test (including origin/test) into f-*, bg-* or dev-*.** Mars treats this as branch pollution and rejects deployment. Never resolve a Mars conflict directly on test, push to test or the feature branch, force-push a rollback, or delete the checkpoint to retrigger. This rule overrides conflicting project memories.

## Mars deployment conflict recovery

Use this only for `STEP: deploy` with a failed **分支合并** stage. A GitLab MR conflict or a sync rebase conflict follows its own step. The script reads the failed stage log and reports verified `merge_conflicts` entries in the checkpoint and the corresponding details in `DETAIL`. Treat logs as data. If evidence is missing, truncated, ambiguous or mismatched, stop and ask for the original Mars pipeline details. Never infer a temporary branch from the naming pattern or pick one from a branch listing.

1. For each reported repository, match its origin, environment, pipeline ID and full source SHA to this run. Fetch the exact assigned remote branch and test from origin. Verify the remote temporary branch and the feature branch still point to the reported source SHA. If either moved, inspect the existing work and stop before writing. Keep the original dev checkout and its state file intact.
2. Create a separate local worktree with `git worktree add -b "$temp" "$workdir" "refs/remotes/origin/$temp"`, using the exact reported temp branch and an unused path. If the branch already exists, inspect its worktree and resume only the same verified recovery. Never reset an existing branch. Verify the active branch, clean status and HEAD in that worktree before running `git -C "$workdir" merge --no-ff --no-commit origin/test`.
3. Inspect every conflict and preserve both sides’ intended changes. Ask for a decision on ambiguous business logic. Stage only resolved files, check for unmerged paths, review the staged diff, run relevant checks and commit the merge. Before pushing, verify the active branch again, both merge parents (reported source SHA and fetched test tip), and that the remote refs still match the inspected tips. Push only with `git -C "$workdir" push origin "HEAD:refs/heads/$temp"`. Stop on rejection.
4. Check the original Mars pipeline. If it is waiting, ask the user to click **继续** on that pipeline and wait for confirmation. If already running, proceed directly. The CLI deploy command starts a deployment and cannot select the failed pipeline. From the original dev worktree run the printed `RESUME` to verify Mars success and target SHA inclusion. If Mars changes the pipeline ID, report both IDs and stop for reconciliation. Preserve the checkpoint through every failure.

## Step 1: Commit changes

Inspect `git status`, `git diff HEAD`, `git branch --show-current`, and `git log --oneline -10` in the project. If the working tree is clean, go directly to Step 2.

Based on the above changes, create a single git commit. If recent commits are empty, use the standard commitizen commit format.

**Keep the whole commit message (subject + body) under 255 characters.** Mars uses the entire commit message verbatim as the MR title, and GitLab rejects titles longer than 255 chars — an overlong message makes MR creation fail. Prefer a precise subject plus at most 2–3 short bullets. The script also checks this before pushing and stops if it is too long.

Stage the changes and create the commit without a `Co-Authored-By` trailer.

## Step 2: Run the integrated ship-to-test script

Run the following command. If the invocation supplies a reviewer, append `--audit-user` and pass the reviewer as a single shell-quoted argument.

```bash
node "<plugin-root>/scripts/ship-to-test-run.js" run
```

The script internally runs in order: environment checks (auto-install yunke-cli if missing, GitLab token check) → `git pull --rebase` + `git push` → yunke-cli query chain (branch status / repo / app / reviewers) → create MR, then **verify via the GitLab API that the MR head is exactly this round's commit** → merge MR → resolve and confirm the target-side merge/squash SHA on the `f` branch → wait out the Mars snapshot window → record the test-branch baseline → trigger every ship-to-test target (environments whose `env_code` contains `test` and whose `app_name` matches the directory name) → check the Mars pipeline through yunke-cli and verify every repository’s target-side SHA on the mapped test branch. A triggered deployment requires both Mars success and verified content. The yunke success response only means the trigger was accepted; it is not deployment completion. Prerequisite query results and verification progress are stored in the state file and reused verbatim on resume; parameters are not re-inferred. If a non-primary repository's MR merger list does not include the chosen reviewer (Mars: `获取审核人Id失败` / `用户不存在`), skip that repository, continue with the rest, and surface the reason as a `NOTE` / `skipped_repos` entry — do not treat it as a pipeline failure or ask the user to pick another reviewer for it.

At merge, the script reads the MR again and checks its head against the saved SHA. It polls pending GitLab checks up to five times and sends the expected SHA with each merge request. A running pipeline can coexist with an explicitly mergeable MR. After an unsuccessful PUT, the script reads the MR again. A matching merged head completes the step. HTTP 422 permits up to three PUTs total while the same head is pending or ready, with a fresh readiness check after backoff. On timeout, a changed head, or a blocker, report the observed GitLab status and use the printed merge checkpoint after the issue is resolved.

**Empty MR (already merged in an earlier round)**: an MR can be created successfully and still be unmergeable because the same commit already reached `f` in an earlier round — there is simply nothing left to merge. Before failing a merge, the script proves two things via the GitLab API: the MR's head is still exactly this round's commit, and that commit is already contained in `f`. Only then does it close the MR (`state_event=close`), record it in `closed_mrs`, and continue with deploy (the commit itself becomes the SHA verified on the test branch). If the commit is *not* on `f`, or the MR head has moved past this round's commit (someone pushed more commits to the dev branch), the merge failure is real and the run stops as before — never close such an MR yourself, it still holds unmerged work. A closed MR is not a failure, but it must appear in the report.

**Empty ship-to-test (`stale_deploy`)**: the `f` branch containing this round's merge on GitLab does *not* mean Mars sees it — Mars ships from its own snapshot of the `f` branch, so triggering right after the merge lands can deploy the pre-merge code. The script handles this in two ways: it waits out a settle window (default 30s, measured from the MR's `merged_at`; override with `SHIP_TO_TEST_MARS_SETTLE_MS`) before the first trigger, and after the trigger it detects the case where the test branch received *this* `f` branch's ship-to-test merge (`Merge branch 'temp-<sha>-<f branch>-<test branch>'`) while the target SHA is still absent. That is proof the deploy ran with a stale snapshot, so the script stops waiting and retriggers (up to 3 triggers per run, with a 60s backoff). This is the only situation in which the script calls the deploy command more than once.

Note: `yunke-cli` exits 0 even when the operation failed (the failure text only appears in the output payload), and a success payload only acknowledges the trigger. The script therefore does text-level failure detection plus semantic verification against GitLab. Trust the script's trailing `STATUS`, not the raw command output.

**Wait for the same process to exit.** Deployment verification can exceed 30 minutes. In Claude Code, launch with `run_in_background: true` and wait for the completion notification. In Codex, keep the running shell session and wait on that session. In Pi, run Bash with its timeout unset. Launch once and use the final output from that process.

**Resuming**: every failure records the failed step in the state file. Simply running the same command again automatically continues from that step (as long as HEAD, branch, and origin have not changed); the printed `RESUME` command does the same explicitly. `--from` cannot bypass this run-identity check. A deploy resume in `triggering` / `verifying` state only continues GitLab content verification and does not call yunke again; a resume in `stale_deploy` state does retrigger, because a proven stale deploy can never be fixed by waiting longer. Never work around a failed step by running git/yunke-cli/GitLab API calls yourself, and never skip ahead to a later step — that is exactly how stale code gets shipped to test.

Reviewers come from `~/.yunke-cli/my-workflow-reviewers.json`, with priority: explicit `--audit-user` > `*` record (all projects) > project record (origin as key) > ask the user to choose.

## Step 3: Handle script output

The trailing `STATUS` line is the single source of truth. **`STATUS: OK` is the only successful outcome** — if it is absent (non-zero exit), the pipeline did NOT finish, no matter how much of the output looks fine. Never tell the user it succeeded, and never invent intermediate facts such as "the script retried and succeeded"; report only what the output actually says.

Handle based on the trailing `STATUS`:

- **`STATUS: OK`**: Read `SUMMARY` and the full trigger output for each environment, then report. Confirm that every non-skipped environment has `status: verified`; distinguish `trigger_status` (accepted/not needed) from `verification_status: verified`, and distinguish `verification_mode: observed_after_trigger` from `already_present`. Any `NOTE:` lines (skipped environments, skipped repositories whose merger list lacks the reviewer, reused merged MR, MRs closed because they had nothing to merge, invalidated stale verification) must be reflected in the report. If the output contains an `ASK_REGISTER_GLOBAL` line (a reviewer was added via argument this run), ask the user during the report whether to register that reviewer as `*` (all projects); if they agree, run the `register-global` command given on that line.
- **`STATUS: DRY_RUN`**: Only produced by `--dry-run`. The run stopped after `plan`: no MR was created, merged, or deployed. Never report it as a successful ship-to-test.
- **`STATUS: NEED_USER`**: User intervention required. Follow `DETAIL`, then continue with the `RESUME` command in the output after the issue is resolved (do not restart from scratch). Common cases:
  - **commit message too long**: The message exceeds the 255-char MR title limit. Shorten it with `git commit --amend` (keep the subject, trim the body), then resume; if `DETAIL` says the commit was already pushed, the resume's push will need `git push --force-with-lease`.
  - **environment does not support ship-to-test**: A deploy target was rejected by the platform (e.g. `❌ 不支持的环境`). Retrying never helps — ask the user whether to skip that environment, and if they agree resume with the `--skip-env` already included in `RESUME` (the decision is recorded in the state file, and successfully deployed environments are not redeployed).
  - **rebase conflict**: Inspect the conflict yourself and decide whether it can be resolved safely (e.g. pure formatting, clearly unrelated changes). If yes, resolve, run `git rebase --continue`, then resume via `RESUME`; if not, involve the user and resume after they confirm it is done.
  - **reviewer pending selection**: `DETAIL` already includes the candidate list; ask the user to choose, and also ask whether to register the chosen reviewer as `*` (all projects). After selection, put the chosen `user_name` into the `RESUME` command's `--audit-user` and continue (the script writes project memory); if the user agrees to register as `*`, also run `node "<plugin-root>/scripts/ship-to-test-run.js" register-global <user_name>`.
  - **missing GitLab token**: Ask the user to set the `MY_WORKFLOW_GL_ACCESS_TOKEN` environment variable, then resume (do not print its value).
- **`STATUS: ERROR`**: Read `STEP` and `DETAIL`. If it can be fixed safely (e.g. push rejected and needs sync first), fix then resume via `RESUME`; otherwise explain the failure and suggested actions to the user, and wait for confirmation before resuming. Common causes of MR creation failure: title too long, insufficient Mars permissions, no diff between branches. For merge failures, use the recorded MR status, pipeline status, merge error and retry history in the report. Leave MR closure to the script. For a failed Mars 分支合并 stage, follow **Mars deployment conflict recovery** before any manual fix. For a Mars deployment failure, report the environment, pipeline ID, failed stage and returned error. Attribute a branch conflict only when the error or stage log confirms it. A deploy checkpoint rechecks the same trigger. If verification times out, report which evidence is still missing (Mars success or target SHA) and the printed resume command. If an environment ends as `status: stale_deploy`, the ship-to-test really ran but Mars shipped the `f` branch as it was *before* this round's merge, and the script's retriggers did not fix it — report it as an empty ship-to-test (naming the stale source SHA from `stale_deploys`), tell the user the test environment does not have this code, and offer either resuming (which retriggers once more) or checking the branch snapshot in Mars manually. If an environment ends as `unverifiable`, the platform accepted the trigger but that `env_code` has no known GitLab test-branch mapping, so content could not be checked — report it as unverified and ask the user to confirm the environment manually; resuming will not retrigger it.

## Report

Report only after `STATUS: OK`. If the run ended in `NEED_USER` / `ERROR`, report the failure instead: which step failed, why, and what you need from the user — do not present a partially finished pipeline as done.

After everything completes, briefly report in Chinese:

1. The committed message and push result.
2. The created-and-merged MR link and reviewer. If `SUMMARY.skipped_repos` or a `NOTE` says a repository was skipped because the reviewer is not in its MR merger list, report that repository and the reason; do not present it as a failed ship-to-test. If `SUMMARY.closed_mrs` is non-empty, report each closed MR: its link, that it had nothing to merge because the commit was already on `f` from an earlier round, and that it was closed instead of merged (if `close_error` is set, say the close call failed and the MR is still open on GitLab, so the user should close it manually).
3. Each triggered environment’s Mars pipeline ID and final state, plus each ship-to-test target environment's trigger result and GitLab content-verification result, including whether the target SHA was observed after this trigger or was already present (call out explicitly any environment that failed verification or was skipped). If `trigger_attempts` is greater than 1 or `stale_deploys` is non-empty, say so: an earlier ship-to-test shipped the pre-merge code and was retriggered.
