# Ignore whitespace

## Context
In `MeetingBoxAgents`, `CampaignPeriodicSearchService.cs` had a method body wrapped in `try { }`. Most of its lines only
gained indentation, but DiffViewer shows them as removed and added (+64 −46) and the two sides no longer line up.
Visual Studio ignores that whitespace. `git diff -w` gives +22 −4, with the same blocks as Visual Studio; changing the
diff algorithm (patience, histogram) makes no difference.

Decided by the user: a new "Ignore whitespace" checkbox in the status bar, **ticked by default**. The "Ignore line
endings" checkbox stays.

## Goal
Re-indented code no longer shows as changed, so the real edits stand out and both sides line up. Unticking the box shows
whitespace changes again.

## Affected existing features
- **Diff (default changes):** whitespace-only differences are no longer marked, including in Python and YAML. The +/−
  counts, Prev/Next and unified view follow. The file list is unchanged.
- **Ignore line endings:** has an effect only while "Ignore whitespace" is unticked, because `-w` also ignores CR.
- **Empty diff message:** "Only whitespace changed." while the new box is ticked.
- **Status bar:** one more checkbox, left of "Ignore line endings"; the left-hand text is clipped earlier.
- **Diff time:** from stage 2, a diff with the box ticked runs `git diff` twice (about 0.1 s each from Git Bash on the
  file above), on the worker thread.

## Stages
### Stage 1: checkbox and `git diff -w`
- Behaviour: the file above shows +22 −4 and lines up as in Visual Studio. Unticking shows +64 −46 again and keeps the
  scroll position. Known gap until stage 2: unchanged lines on the left show the new file's indentation, because git
  prints them from the new file only.
- Changes:
  - `ignore_space` next to `ignore_eol` in `DiffRequest`, `DiffResult` and `app`; one more argument to
    `git_request_diff` (2 call sites).
  - `load_diff` (`src/git.c`) starts the command with `diff -w ` when it is set.
  - `src/main.c`: `space_field` rect in `layout()`; drawn in `main_paint`; toggled in `WM_LBUTTONDOWN` through the
    existing `reload_diff`. The checkbox drawing becomes one function, since two fields now use it.
- How to check: open the repo above, compare the counts with `git diff -w --numstat`, toggle both boxes, and view a file
  with only indentation changes.
- New files/structs: none.
- Files touched: `src/app.h`, `src/git.c`, `src/main.c`, `docs/history.md`, `CLAUDE.md` (git command list).
- [x] done

### Stage 2: the left side keeps its own indentation
- Behaviour: side by side, unchanged lines on the left show the old file's text, as in Visual Studio. Selecting and
  copying on the left gives the old text. Unified view shows the new text for them.
- Changes:
  - `load_diff`: when `ignore_space` is set and the diff has both old and new lines, run the same diff without `-w`
    into the same arena. Its context and removed lines are the whole old file in order (checked against `git show` for
    the file above).
  - `DiffResult.old_lines`: one `DiffLine` array block, parallel to `lines`, holding the old text's span for each row;
    NULL when the second run was not needed. If the old line counts differ (the repo changed between the two runs), it
    stays NULL and the folder watcher reloads the diff.
  - `max_line_len` also covers the old lines, for the horizontal scroll range.
  - `src/main.c`: one function returns a line's span for a side. `draw_code`, `diff_hit`, `select_word`, `select_all`,
    `copy_selection` and `line_bytes` use it.
  - Find keeps searching the new text of unchanged lines. Matches are highlighted at the right place on both sides.
- How to check: compare the left side with `git show :<file>`; select and copy on each side; find a word in re-indented
  code; check a staged file, a renamed file and a ref compare.
- New files/structs: none.
- Files touched: `src/app.h`, `src/git.c`, `src/main.c`, `docs/history.md`.
- [x] done

## Out of scope
- Remembering the checkbox between runs.
- Marking whitespace-only lines in a subtle color.
- Hiding whitespace-only files from the file list.

## Verification (each stage)
- `build.bat` has no warnings. `build\DiffViewer.exe --perf .` stays within 4 MB private memory and 100 ms startup. Also
  run `--perf` on MeetingBoxAgents, since stage 2 holds a second copy of the diff text.
- Run the app with the `control-exe` skill and compare with the Visual Studio screenshot.
- Before writing code, copy this plan to `docs/plans/ignore-whitespace.md`. Stop for review and commit after stage 1.
