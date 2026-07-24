---
name: merge-conflict-resolution
description: Resolve git merge conflicts between two branches (e.g. merging main/develop into a feature branch, or a feature branch into main/develop), keeping all changes from both sides. Use when the user asks to resolve merge conflicts, merge one branch into another, or says things like "help me merge X into Y" or "we have conflicts to resolve."
---

# Merge Conflict Resolution

Goal: end with every change from **both** branches present, nothing silently
dropped, and a working tree that actually builds/lints clean.

## Known trap: silent content loss with no markers

git can mark a file as `UU` (both modified) in `git status` while leaving
**zero** `<<<<<<<`/`=======`/`>>>>>>>` markers in the working tree — and the
content it wrote is missing additions from **both** sides, not just one. This
has happened repeatedly in this repo on files where both branches added
independent content in the same area (new Drupal update hook functions, new
form fields). **"No markers" does not mean "resolved."** Always verify.

## Workflow

1. **Orient.** Identify source and target branch. Run in parallel:
   - `git status`
   - `git log --oneline -15 <other-branch>` and `git log --oneline -15 HEAD`
   - `git diff --name-only --diff-filter=U` (list of conflicted paths)

2. **For each conflicted file, check for real markers first:**
   ```
   grep -c "<<<<<<<\|=======\|>>>>>>>" <file>
   ```
   - **Markers found** → resolve by hand (see step 3).
   - **Zero markers but file is listed as `UU`** → red flag, not a green
     light. Force real markers back before trusting the content:
     ```
     git checkout --conflict=merge -- <file>
     ```
     This rewrites the file with proper `<<<<<<< ours` / `=======` /
     `>>>>>>> theirs` sections so you can resolve it like any other conflict.

3. **Resolve as a true union**, not a pick-one-side merge, whenever both
   sides added independent, non-overlapping content — this is the common
   case (new config keys, new schema fields, new update hook functions, new
   form fields). Read enough surrounding context on both sides to confirm
   they're additive rather than actually competing edits to the same logic;
   don't default to "ours wins" or "theirs wins."

4. **Special case — sequential ID/version markers** (e.g. Drupal update
   hooks like `mymodule_update_9133()`, migration version numbers, schema
   version constants): if both sides added new ones, check whether the
   numbers collide.
   - Grep the highest existing number across the merged result.
   - If both sides picked genuinely different numbers, keep both as-is.
   - If they collide, renumber the later one(s) to stay unique and
     increasing — never delete either side's logic to resolve the collision.

5. **After resolving each file:**
   - Re-grep that file for leftover markers.
   - Syntax-check touched/added PHP: `php -l <file>`.
   - Sanity-check touched YAML config (parses, no duplicate keys).

6. **Stage and do a final sweep across the whole merge**, not just the files
   you touched — see checklist below.

## Post-merge verification checklist

Run all of these before considering the merge resolved. Report any failures
before proceeding to commit.

- [ ] No stray markers anywhere in the staged diff:
      `git diff --cached | grep -n "^<<<<<<<\|^=======$\|^>>>>>>>"` → empty
- [ ] No unmerged paths left: `git diff --name-only --diff-filter=U` → empty
- [ ] For every file that was `UU` at any point with zero markers (the silent
      -drop trap above), diff the final resolved content against **both**
      parent branches individually to confirm nothing vanished:
      `git diff <source-branch> -- <file>` and
      `git diff <feature-branch> -- <file>`
      Read these diffs — don't just check they run. You're looking for
      additions from either side that aren't present in the final file.
- [ ] `php -l` every touched/added `.php` and `.install`/`.module` file
- [ ] Check for duplicate function/hook names the merge may have introduced,
      e.g.:
      `grep -o "function <prefix>_update_[0-9]*" <file> | sort | uniq -c`
      any count > 1 is a real collision to fix
- [ ] `git diff --cached --stat` as a final sanity pass — the file list
      should read as "everything in source branch + everything in feature
      branch," nothing more, nothing less. Investigate anything unexpected.
- [ ] If the diff touched Drupal config (`config/**/*.yml`) or introduced a
      new integration, tell the user what manual follow-up is needed (config
      import, cache rebuild, manual view/block placement, admin form values)
      rather than assuming it's covered by the merge commit itself.

Only after all boxes are clean should you hand it back for `git commit` —
don't commit on the user's behalf unless they've asked you to.