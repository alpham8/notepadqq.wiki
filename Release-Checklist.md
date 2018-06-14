The following need to be done when releasing a new version:

* **Source:** Update the `POINTVERSION` macro in [notepadqq.h](https://github.com/notepadqq/notepadqq/blob/master/src/ui/include/notepadqq.h).
* **Git:** Create new tag to denote version.
* **Github:** Draft a new release on the [releases page](https://github.com/notepadqq/notepadqq/releases).
* **AppStream:** Add/Update the release tag in [AppData.xml](https://github.com/notepadqq/notepadqq/blob/master/support_files/notepadqq.appdata.xml) ([Example](https://github.com/endless-sky/endless-sky/pull/3455/files#diff-da8f45034ed2a1c475df2d6e75934698R33))
* **Manpage:** Update version and date info in [notepadqq.1](https://github.com/notepadqq/notepadqq/blob/master/support_files/manpage/notepadqq.1).
* **Snapcraft:** Update version info in [snapcraft.yaml](https://github.com/notepadqq/notepadqq/blob/master/snap/snapcraft.yaml).

Optional, but should really be done:

* Test on our [most common configurations](https://notepadqq.com/api/stat/view.html) to make sure we don't have any big distro-specific issues (such as Qt version compile-time incompatibilities).