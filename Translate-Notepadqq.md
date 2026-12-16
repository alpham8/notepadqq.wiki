> **Source:** This page is based on [Translate Notepadqq](https://github.com/notepadqq/notepadqq/wiki/Translate-Notepadqq)
> in the wiki of the original Notepadqq project, written by its contributors, and updated for this fork: the project
> files are CMake now instead of qmake.

### 0. Download the code

We suggest to fork the project and clone it using git.

### 1. Create or Update a Translation File

Run the following command from the source directory:

    lupdate -no-obsolete src/ui -ts src/translations/notepadqq_xx.ts

where `xx` in `notepadqq_xx.ts` is the code of the language you're working on, for example `it`, `fr`, `de`, `pl`, and so on.
If you don't know the two letters code for your language, you can find it here: https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes.

This will generate or update the file `src/translations/notepadqq_xx.ts`.

### 2. Add a new file to the build

If you're creating a new translation file, add its path to the list `NQQ_TS_FILES` in `CMakeLists.txt`, in
alphabetic order:

```cmake
set(NQQ_TS_FILES
    src/translations/notepadqq_de.ts
    # ...
    src/translations/notepadqq_xx.ts # Add this line
)
```

The build compiles it and adds it to the application's resources; nothing else needs to change.

### 3. Translate the generated file

You can use Qt Linguist to translate the file:

    linguist src/translations/notepadqq_xx.ts

At this point, you can rebuild Notepadqq to let it use the new localization.

Send translations as their own pull request, with a commit such as `l10n: update Italian translation`. Pull
requests for features do not update the translation files.

Read more: https://doc.qt.io/qt-6/linguist-manager.html
