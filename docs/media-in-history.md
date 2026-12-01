# Review and concept media lives in Git history

The repository keeps only media that the apps, a test or a living document loads or names, and
nothing a script here can rebuild. Review captures, concept frames and comparison renders are
evidence of past work. They stay in Git history and leave the current tree. The owner set this
rule on 2026-12-01. It replaces the rule applied that morning, which kept any capture a document
cited.

## What left the tree on 2026-12-01

The last commit that holds every file below is `f3630da`.

| Folder | Files | MiB |
|---|---|---|
| `docs/evidence/screen-reviews` (that morning, pull request 174) | 192 | 45.8 |
| `docs/design/concepts/family-2026-10-15` (the frames of concepts 1 and 3) | 36 | 9.03 |
| `docs/evidence`, outside `screen-reviews` | 49 | 6.89 |
| `docs/evidence/screen-reviews` | 45 | 6.57 |
| `apps/desktop/ui-harness/concepts/out` | 27 | 5.91 |
| `apps/desktop/ui-harness/visual-treatments/out` | 56 | 5.13 |
| `docs/design/concepts/ipad-icon-2026-10-14` (renders and the two comparison sheets) | 12 | 4.79 |
| `docs/design/concepts/ipad-2026-10-14` | 44 | 4.02 |
| `apps/desktop/ui-harness/palette-studies` | 33 | 3.95 |
| Total of the second pass (every row but the first) | 302 | 46.30 |

The second pass removed 221 PNG and 81 JPEG images. Every record, brief, manifest, JSON receipt,
script, page and stylesheet in those folders is still here.

## What a script rebuilds

Both harness comparisons were rebuilt on 2026-12-01 in a checkout of this change, with their
`out/` folders absent. `.gitignore` now ignores both folders.

- `apps/desktop/ui-harness/visual-treatments/capture.sh` exited 0 and wrote the 32 frames that
  `compare.html` loads, at 1080 × 900, the size of the removed ones. It does not write the 24
  frames of the four rejected treatments that `compare.html` omits (`native-editorial`,
  `precision-utility`, `private-notebook`, `quiet-folio`). Read those from history.
- `apps/desktop/ui-harness/concepts/capture.sh` exited 0 and wrote the 24 frames that
  `compare.html` loads. They came out at 1080 × 900. The removed frames were 2160 × 1800, so the
  frames the 2026-09-02 selection was made from are the ones at `f3630da`. Nothing writes the
  three `out/specimen` sheets.

Both scripts need the `preview` and `browse-*` commands of the workstation that made them. Run
one before opening its `compare.html`, which shows empty tiles without `out/`.

Not rebuilt in this pass, so read them from history: the palette study captures
(`palette-studies/capture.py` renders the app as it is now, not as it was at `02f8500`), the
concept frames under `docs/design/concepts`, and the icon renders.

## What stayed

- The 18 Rail frames, `docs/design/concepts/family-2026-10-15/2-*.png` (4.31 MiB). `DESIGN.md`
  names them as the static reference the product must match.
- The 16 captures in `docs/evidence/screen-reviews/rail-refinement-20261103` (4.89 MiB), added
  on 2026-11-03. They are under 30 days old.
- `docs/evidence/screen-reviews/captures/tonal-ledger-fidelity-2026-09-03/installed-0.6.1-dark.png`
  (0.76 MiB). `docs/distribution-runbook.md` names it.
- The 10 SVG layers inside the `.icon` documents under
  `docs/design/concepts/ipad-icon-2026-10-14`. They are icon sources, not renders.
- Media outside `docs` and `apps/desktop/ui-harness` was not in scope: the app icons, the README
  images and the audio fixtures under `spike/`.

## Pages and records that point at removed files

- `docs/design/concepts/family-2026-10-15/compare.html` now shows only the Rail column. The
  frames of concepts 1 and 3 are gone, and so are the five shipped-app captures it showed beside
  them (from `docs/evidence/transcribing-meeting-2026-10-07` and from
  `docs/evidence/screen-reviews/captures`).
- `apps/desktop/ui-harness/palette-studies/index.html` shows empty tiles. The conclusion is in
  `NOTES.md` beside it: Lavender Haze was selected on 2026-09-08.
- The README files of the three concept folders, and of concepts A, B2 and C of the icon round,
  name frames and renders that are no longer here.
- `decisions/ipad-concept-selection-2026-10-14.md` links one iPad frame, and
  `decisions/ipad-icon-selection-2026-10-14.md` links one home-screen capture under
  `docs/evidence/screen-reviews/ipad-icon-2026-10-15`.
- The reviews, briefs and manifests under `docs/evidence` name captures that are no longer here.

Each of those files resolves at `f3630da`.

## Getting a file back

To read one file, run `git show f3630da:<path> > <file>`. To look at a whole folder, run
`git checkout f3630da -- <folder>`, and undo it afterwards with
`git restore --staged --worktree <folder>`. Do not commit the restored files. Looking at an old
frame is not a decision to restore a retired screen or design system; `AGENTS.md` says that
needs a new operator decision.

## New captures

Keep the captures of a review that is still open, as `AGENTS.md` asks for a changed surface.
Remove them in the change that closes the review.
