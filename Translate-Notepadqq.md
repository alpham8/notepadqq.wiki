### 1. Create or Update a Translation File

Run the following command:

    lupdate -no-obsolete src/ui/ui.pro -ts src/translations/notepadqq_xx.ts

where `xx` in `notepadqq_xx.ts` is the code of the language you're working on, for example `it`, `fr`, `de`, `pl`, and so on.
If you don't know the two letters code for your language, you can find it here: https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes.

This will generate the file `src/translations/notepadqq_xx.ts`.

### 2. Translate the generated file

You can use Qt Linguist to translate the file:

    linguist src/translations/notepadqq_xx.ts



Read more: http://doc.qt.io/qt-5/linguist-manager.html