> **Source:** This page is copied from [PNGs color profiles](https://github.com/notepadqq/notepadqq/wiki/PNGs-color-profiles) in the wiki of the original Notepadqq project, written by its contributors.

See https://github.com/notepadqq/notepadqq/issues/77

Fix color profile (and drastically reduce images size) by running:

    for f in *.png; do convert $f -strip -define png:color-type=6 $f; done