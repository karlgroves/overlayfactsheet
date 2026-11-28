# overlayfactsheet — Backlog plan

As of 2026-11-28. Tier 6. Tracker: GitHub karlgroves/overlayfactsheet.
Sources read: 8 open issues, 3 open PRs, memory `backlog/github/karlgroves__overlayfactsheet.md`,
no Jira, local `origin/main`@589c543 (2026-09-30) and `origin/develop`@8e95190 (2026-11-14),
`gh pr view` on #1450/#1452/#1453/#1455 (read-only).
Not checked: a local Hugo build today; the live overlayfactsheet.com content. Refs were not
fetched.

## Goal

The approved PRs land, and `develop` reaches `main` in one content release. Then the
fixes already on `develop` (#1448, #885, #111, #1454) are live and their issues close.
Owner-parked research items stay parked.

## Definition of Done

- [ ] PR #1453 merged (README `config.toml` fix).
- [ ] PR #1455 merged; `bash scripts/verify-build.sh` runs after `hugo --gc --minify`; #1454 closed.
- [ ] PR #1452 merged ("What to do instead" section); #111 closed.
- [ ] Local gate passes on `develop`: `hugo --gc --minify`, then
      `python -m unittest discover -s .github/scripts` (venv with pyyaml), then
      `python .github/scripts/translation_status.py --check`, then `scripts/verify-build.sh`.
- [ ] Karl merges the `develop` -> `main` release PR. `git merge-base --is-ancestor 0ec27fc origin/main` succeeds.
- [ ] #1448 and #885 closed after their commits are ancestors of `main`.
- [ ] Every merged PR has a `/pr-review` verdict recorded at its head SHA.

Nothing outside this list is required for Done.

## Current state

- measured: `origin/main` has not moved since 2026-09-30 (589c543). All content since then
  is only on `develop` and absent from the live site (memory 2026-11-13).
- measured: open PRs, all base `develop`, all with an approved pr-drain verdict:
  - #1453 at 660a5bf9: approved. Karl said "Leave it open" (memory 2026-11-14).
  - #1452 at 9a4f9ce1: approved, round 2. Closes #111.
  - #1455 at af25d785: approved, round 2. Karl chose to leave it (memory 2026-11-16). Closes #1454.
- measured: #885's PR #1450 merged 2026-11-14 into `develop`. #1448's signature landed in
  0ec27fc (PR #1449) on `develop`.
- measured: Actions do run in the karlgroves org (memory 2026-11-14).
- measured: the main checkout is on `feature/content-revisions` (upstream gone), with
  untracked `public/`, `.hugo_build.lock`, `package-lock.json`. Pre-existing; do not touch.
- measured: local branches `issue-drain/425-readability-edits` and
  `issue-drain/885-other-overlay-quotes` map to merged PRs #1451 and #1450.

## Finish first: existing work

1. #1453, #1455, #1452: Karl decides whether to merge (Decision 1). If any head moves,
   re-run `/pr-review` first; the verdicts pin the SHAs above.
2. Then the release PR `develop` -> `main`.
WIP rule: no new item starts while more than 3 PRs are open. No new PRs are planned.

## Work items (in order)

### Milestone 1 — land approved work

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| PR #1453 README fix | merged | `gh pr view 1453 --json state` | S | Decision 1 |
| PR #1455 / #1454 verify-build script | merged | `bash scripts/verify-build.sh` exits 0 after a Hugo build | S | Decision 1 |
| PR #1452 / #111 "What to do instead" | merged | local gate above; section 9 renders in `public/en/index.html` | S | Decision 1 |

### Milestone 2 — content release

| Ref | Done when | Verify | Size | Depends on |
|---|---|---|---|---|
| Release `develop` -> `main` | Karl merges; release tag and notes created by the release workflow | `git log origin/main -1`; `gh release list` | S | Milestone 1, Decision 2 |
| #1448, #885 close-out | both closed with the merge commit cited | `git merge-base --is-ancestor <fix> origin/main` | S | release |

Signature fork PRs have empty bodies, so #1448 needs a manual close (memory 2026-11-07).

## Close or defer (not in this plan)

- Defer #6 (environmental cost): owner decision 2026-11-06, reconfirmed 2026-11-07. No text
  without a measured primary source. Do not re-triage. Returns when a source is linked.
- Defer #927 (SEO impact): same owner decision as #6. Do not re-triage.
- Defer #1279 (Swedish translation): blocked until a Swedish speaker translates the 24
  fallback keys (decision 2026-11-06).
- Defer #1434 (notify translators): blocked on owner action; no in-repo work left
  (issue comment 2026-11-07).

## Decisions needed from Karl

1. Merge the three approved PRs #1453, #1455, #1452 now? Recommended: yes; each is
   reviewed and small, and you held them on 2026-11-14/16. Blocks: Milestone 1.
2. Release `develop` to `main` after that? Recommended: yes; the live site is two months
   behind and three issues wait on it. Blocks: Milestone 2.

## Guardrails against drift

- New issues filed after 2026-11-28 do not enter this plan unless they block a Done line.
  They go to the tracker, not here.
- No refactors, upgrades or "while I'm here" changes beyond the listed items.
- Each PR maps to one listed item and says "Closes #N" or "Part of #N".
- Change this plan only by editing it with a dated Change log line stating why.
- Stop condition: when every Done line is checked, stop and report. Do not keep polishing.
- Do not re-triage #6, #927, #1279 or #1434. They carry owner decisions.
- No heading-key or anchor renames. They force re-translation in every language (2026-11-07).
- No fact-sheet claim without a primary source.
- Close a content issue only after its commit is an ancestor of `main`.
- Stage files by absolute path; the bulk-add hook rejects some relative forms here.

## Risks

1. measured: Hugo is pinned at 0.93.3 but local Homebrew is 0.169. Mitigation: memory says
   0.169 builds all 10 languages clean; still diff `public/` on the release PR.
2. measured: a worktree Hugo build leaves `public/` and `.hugo_build.lock`. Mitigation:
   `git worktree remove --force` after the build.
3. hypothesis: merging #1452 after #1453/#1455 moves heads and voids verdicts. Mitigation:
   merge without rebasing where GitHub allows; else re-run `/pr-review`.

## Change log

- 2026-11-28: Created from the backlog (8 issues, 3 PRs, no Jira).
