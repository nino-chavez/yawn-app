# Screen reviews

This folder holds the record of each screen review. The captures a review judged sit in a folder named after the review, either beside the record or under `captures/`.

## Captures from before November 2026

Most screenshots added before November 2026 are no longer in the working tree. They were removed on 2026-12-01 to keep the clone small: 192 files, 45.8 MiB. The review records are unchanged, so a record in this folder may still name a capture that is not on disk.

46 older captures were kept. A capture stayed when a file outside this folder names it, by path or by file name. A whole folder stayed when a file outside links to it and the removal would have left it empty.

Nothing left the history. To look at a removed capture again, check its folder out of the last commit that had it:

    git checkout f3630da -- docs/evidence/screen-reviews/<folder>

For a folder under `captures/`, use `captures/<folder>` as the last part of the path. The command also stages the files. When you are done, put the folder back so the captures are not committed again:

    git restore --staged --worktree docs/evidence/screen-reviews/<folder>
