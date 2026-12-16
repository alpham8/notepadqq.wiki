> **Source:** This page is based on [How to update CodeMirror](https://github.com/notepadqq/notepadqq/wiki/How-to-update-CodeMirror)
> in the wiki of the original Notepadqq project, written by its contributors, and updated for this fork: CodeMirror
> is no longer kept in a separate fork, but in the source tree.

### Update CodeMirror

Notepadqq keeps CodeMirror 5 in `src/editor/libs/codemirror`, taken from the npm package `codemirror`.
Notepadqq's own changes to it are listed in
[`NQQ-PATCHES.md`](https://github.com/alpham8/notepadqq/blob/master/src/editor/libs/codemirror/NQQ-PATCHES.md) in that
directory. `lib/codemirror.js` is the unchanged upstream build.

To update to a new version:

1. Download the npm package of the new version, for example with `npm pack codemirror@5.65.21`, and check its
   integrity.
2. Replace `src/editor/libs/codemirror` with the package's contents, keeping `NQQ-PATCHES.md`.
3. Apply the changes listed in `NQQ-PATCHES.md` again, including the modes and addons Notepadqq added.
4. Update the version and the date in `NQQ-PATCHES.md`.
5. Build and run the tests (`ctest --preset release`).

### Add any new Language to Nqq

You can run the following command to get an idea of what modes were introduced between two versions:

    git diff <old commit> <new commit> -- src/editor/libs/codemirror/mode/meta.js

Then, follow the instructions on [how to add a new mode](How-to-let-Notepadqq-see-a-new-CodeMirror-language-(mode)).
