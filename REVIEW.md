---
pr: openshift-eng/ai-helpers#841
title: "feat(openshift-developer): treat needs-rebase as CI work"
head_sha: 63debb85d96a63efc43ba25f9f0ccdc63266eb4a
base: main
reviewed_at: 2026-11-03T15:26:02Z
verdict: request-changes
---

# Review

## Verdict
The approach is sound and well-tested; tighten one control-flow ambiguity in `address-ci-failures` Step 0b before merge so a no-op "rebase" cannot silently defer genuine failures.

Adding `needs-rebase` as a synthetic `bucket: "rebase"` check and teaching `ci_decision` to compare runs by `name`+`link` are both minimal, correctly scoped changes with good unit coverage. `make update` is a no-op and the version bump is consistent. The remaining concern is in the prose the agent executes, not the Python: the "skip when up to date" branch does not explicitly gate the rebase step, which can mis-set `REBASE_RESULT` to `rebased` and, via Step 0b item 8, cause all other failing checks to be deferred on an unchanged HEAD.

## What this PR does
- Maps PR labels to synthetic check entries via a shared `scripts/label_checks.py`; `needs-rebase` becomes `{"name":"label/needs-rebase","state":"LABEL","bucket":"rebase","link":""}` and is appended to `failing_checks`.
- Changes `ci_decision` to compare `(name, link)` sets instead of names, so a retest of the same check on the same HEAD that fails again reopens `CI_WORK=yes`.
- Adds `address-ci-failures` Step 0b: strip rebase entries, rebase onto the base branch, resolve conflicts, verify, and either publish (pipeline in `--ci`, confirmed force-push otherwise) or report failure.
- Defers other failing checks after a real rebase, since they ran against the pre-rebase HEAD.
- Updates both SKILL descriptions, the plugin README, and bumps `openshift-developer` to 1.1.37 in `plugin.json` and `marketplace.json`.

## Findings

### [should-fix] No-op rebase can be recorded as `rebased`, deferring real failures
- where: `plugins/openshift-developer/skills/address-ci-failures/SKILL.md:131-140`
- concern: Step 2 computes `REBASE_RESULT=up_to_date` but step 3 then unconditionally says `git rebase`. If a stale `needs-rebase` label survives (the Prow-lag case this step explicitly anticipates) and the agent runs the no-op rebase, recording `rebased` makes step 8 defer every other failure even though HEAD did not move. A genuine PR-caused failure would then be neither fixed nor reported. Make the skip explicit (e.g. gate steps 3-5 on `REBASE_RESULT` being unset, or use an `else`).
- excerpt: |
    2. **Skip when up to date**: Prow can take a few minutes to remove the label after a push.

       ```sh
       git fetch "$TARGET_REMOTE" "$BASE_BRANCH" || exit 1
       if git merge-base --is-ancestor "$TARGET_REMOTE/$BASE_BRANCH" HEAD; then
         REBASE_RESULT=up_to_date
       fi
       ```

    3. **Rebase**: `git rebase "$TARGET_REMOTE/$BASE_BRANCH"`.

### [nit] Label lookup block is ambiguous about the `--failing-checks` path
- where: `plugins/openshift-developer/skills/address-ci-failures/SKILL.md:41-46`
- concern: The shell block sits in the main flow, and only a preceding clause says to use it "Without `--failing-checks`". Its placement before the `--failing-checks` bullet invites running it unconditionally, where a transient label fetch would `exit 1` despite the checks already being supplied. There is also no concrete shell to derive `REBASE_REQUESTED` from the provided array. Consider two explicit branches, with a `jq` one-liner for the `--failing-checks` case.
- excerpt: |
    `has-review-work` also reports labels that need branch work as synthetic entries with `"state": "LABEL"`. Before any other filtering, remove every entry with `"bucket": "rebase"` ... Without `--failing-checks`, derive the label entries with the same mapping `has-review-work` uses. Stop if the lookup fails; a failed lookup is not "no label":

       ```sh
       PR_LABELS_JSON=$(gh pr view "$PR_NUMBER" --repo "$REPO" --json labels) || exit 1
       LABEL_ENTRIES=$(printf '%s' "$PR_LABELS_JSON" | python3 "${CLAUDE_SKILL_DIR}/../has-review-work/scripts/label_checks.py") || exit 1
       REBASE_REQUESTED=$(printf '%s' "$LABEL_ENTRIES" | jq 'any(.[]; .bucket == "rebase")')
       ```

### [nit] Import order breaks alphabetical grouping
- where: `plugins/openshift-developer/skills/has-review-work/scripts/collect_review_work.py:19-21`
- concern: `is_slash_command_only` sorts before `label_checks`; the new import was inserted between them. No linter enforces this, so it is purely cosmetic.
- excerpt: |
    from filter_optional_checks import filter_checks
    from label_checks import label_checks, validate_labels
    from is_slash_command_only import is_slash_command_only

## Checked
- `python3 -m pytest plugins/openshift-developer/skills/has-review-work/scripts/ -q`: 51 passed, 5 subtests passed.
- `skillsaw 0.19.0` (the `make lint` tool) against the repo: 0 errors, 0 warnings, grade A+, baseline unchanged (4 pre-existing stale entries only).
- `make update` equivalents (`fix_frontmatter_quotes.py`, `sync_marketplace_versions.py`) produce no diff; `plugin.json` and `marketplace.json` both report 1.1.37.
- The exact CLI invocation documented in Step 0 works: valid labels emit the rebase entry, `[]` emits `[]`, invalid JSON exits 1 with nothing on stdout; the `jq` expression yields `true`/`false`.
- Backward compatibility for callers that omit `link`: `check_runs` normalizes missing/empty to `""`, and `test_previous_checks_without_a_link_match_empty_link` covers it.
- Cross-references resolve: `address-review-pr` Step 3.5 and Step 2's `gh api` comment pattern both exist.
- No in-repo consumer of `FAILING_CHECKS` needs the rebase exception; the PR correctly records that as an `openshift/release` follow-up.
- `has-review-work` still emits the same four `--ci` lines; `FAILING_CHECKS` gains entries but keeps its shape.

## Open questions
- Retest detection now depends on `link` changing per run. For a status context whose `target_url` is stable (or empty), a rerun will not change the `(name, link)` tuple and the second failure stays `CI_WORK=no`. Is that acceptable, and should the SKILL call out the limitation? This is fine for Prow, where the job URL is unique per run.
- Would an `address-ci-failures` eval case for the `needs-rebase` path be worthwhile? The skill already has classification evals, but none exercises Step 0b. Not required for this PR.
