### 0. Download the code

We suggest to fork the project and clone it using git.

### 1. Create or Update a Translation File

Run the following command:

    lupdate -no-obsolete src/ui/ui.pro -ts src/translations/notepadqq_xx.ts

where `xx` in `notepadqq_xx.ts` is the code of the language you're working on, for example `it`, `fr`, `de`, `pl`, and so on.
If you don't know the two letters code for your language, you can find it here: https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes.

This will generate the file `src/translations/notepadqq_xx.ts`.

### 2. Update the project file

If you're creating a new translation file, add the corresponding path to `src/ui/ui.pro`, inside the `TRANSLATIONS` variable in alphabetic order:

```qmake
TRANSLATIONS = \
    ../translations/notepadqq_de.ts \
    ../translations/notepadqq_fr.ts \
    # ...
    ../translations/notepadqq_pl.ts \
    ../translations/notepadqq_xx.ts # Add this line
```
Then do the same thing for the `QMAKE_CLEAN` variable.

In addition, you should edit `src/ui/resources.qrc` and, in the `/translations` section, add the corresponding line like this:

```xml
<qresource prefix="/translations">
    <file alias="notepadqq_de.qm">../translations/notepadqq_de.qm</file>
    <file alias="notepadqq_fr.qm">../translations/notepadqq_fr.qm</file>
    <file alias="notepadqq_hu.qm">../translations/notepadqq_hu.qm</file>
    <!-- ... -->
    <file alias="notepadqq_xx.qm">../translations/notepadqq_xx.qm</file> <!-- Add this line -->
</qresource>
```

### 3. Translate the generated file

You can use Qt Linguist to translate the file:

    linguist src/translations/notepadqq_xx.ts

At this point, you can rebuild Notepadqq to let it use the new localization.

Read more: http://doc.qt.io/qt-5/linguist-manager.html