# Screen reviews

This folder holds the record of each screen review. The captures a review judged sit in a folder named after the review, either beside the record or under `captures/`.

## Captures from before November 2026

Screenshots added before November 2026 are no longer in the working tree, with one exception. They were removed on 2026-12-01 in two passes, 237 files and 52.4 MiB from this folder. The rule is in [media-in-history.md](../../media-in-history.md): the repository keeps only media that the apps, a test or a living document loads or names, and a capture that only a review record cites lives in Git history. The review records are unchanged, so a record in this folder may still name a capture that is not on disk.

The first pass kept 46 older captures because a file outside this folder named them or linked to their folder. The second pass removed 45 of them. The one that stayed is `captures/tonal-ledger-fidelity-2026-09-03/installed-0.6.1-dark.png`, which `docs/distribution-runbook.md` names. The 16 captures in `rail-refinement-20261103` also stayed: they were added on 2026-11-03 and are under 30 days old.

Nothing left the history. To look at a removed capture again, check its folder out of the last commit that had it:

    git checkout f3630da -- docs/evidence/screen-reviews/<folder>

For a folder under `captures/`, use `captures/<folder>` as the last part of the path. The command also stages the files. When you are done, put the folder back so the captures are not committed again:

    git restore --staged --worktree docs/evidence/screen-reviews/<folder>
