> **Source:** This page is based on [How to let Notepadqq see a new CodeMirror language (mode)](https://github.com/notepadqq/notepadqq/wiki/How-to-let-Notepadqq-see-a-new-CodeMirror-language-%28mode%29)
> in the wiki of the original Notepadqq project, written by its contributors, and updated for this fork: the languages
> are listed in `Languages.json` now.

How to let Notepadqq see a new mode in `src/editor/libs/codemirror/mode/<newmode>`.

1. If the mode is not part of CodeMirror, add it to `src/editor/libs/codemirror/mode/<newmode>` and list it under
   "Added by Notepadqq" in `src/editor/libs/codemirror/NQQ-PATCHES.md`.
2. In `src/editor/Languages.json`, add an entry for the new language: its `name`, the CodeMirror `mode`, the `mime`
   type and the `fileExtensions` (or `fileNames`) it is detected by.
3. In `src/editor/index.html`, add a `<script>` link to the javascript file within
   `src/editor/libs/codemirror/mode/<newmode>`.
