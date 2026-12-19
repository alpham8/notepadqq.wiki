> **Source:** This page is based on [Release Checklist](https://github.com/notepadqq/notepadqq/wiki/Release-Checklist) in
> the wiki of the original Notepadqq project, written by its contributors, and updated for this fork's release
> workflow.

The following need to be done when releasing a new version:

* **Source:** Set the `POINTVERSION` macro in
  [notepadqq.h](https://github.com/alpham8/notepadqq/blob/master/src/ui/include/notepadqq.h) to the version, without
  "+git", and the version in `project()` in
  [CMakeLists.txt](https://github.com/alpham8/notepadqq/blob/master/CMakeLists.txt) to the same.
* **AppStream:** Add a release entry to
  [com.notepadqq.Notepadqq.metainfo.xml](https://github.com/alpham8/notepadqq/blob/master/support_files/com.notepadqq.Notepadqq.metainfo.xml).
* **Manpage:** Update version and date info in
  [notepadqq.1](https://github.com/alpham8/notepadqq/blob/master/support_files/manpage/notepadqq.1).
* **macOS runners:** GitHub often cancels macOS jobs because it has no runner free. `tools/github-ci.py` reruns them
  until they ran: `tools/github-ci.py merge <PR>... --dry-run-tag v<version>` merges the pull requests once all their
  checks passed and then does the dry run below; `tools/github-ci.py release <run> v<version>` follows the release
  run. Started with `systemd-run --user`, it keeps running when the terminal closes; see `--help`.
* **Dry run:** Run the release workflow without publishing anything:

      gh workflow run release.yml -R alpham8/notepadqq --ref master -f tag=v<version> -f dry_run=true

  It builds the `.deb` and `.rpm` packages, the AppImages and the macOS disk image, and installs every `.deb` and
  `.rpm` on a clean system of its distribution. All jobs must pass.
* **Git:** Create the tag `v<version>` on master and push it.
* **GitHub:** Create the release for the tag as a draft, with the release notes:

      gh release create v<version> -R alpham8/notepadqq --draft --verify-tag --title "Notepadqq <version>" --notes-file <notes>

* **Release workflow:** GitHub starts no workflow for a draft, so start it on the tag:

      gh workflow run release.yml -R alpham8/notepadqq --ref v<version> -f tag=v<version>

  It builds and checks all packages, attaches them to the draft and then publishes the release.
* **Afterwards:** Set `POINTVERSION` to the next version with "+git", for example `2.2.1+git`.

`build-tools/package-linux-distro.sh` refuses to package a release whose tag, `CMakeLists.txt` version and
`POINTVERSION` do not match, so a "+git" build cannot end up in a release.
