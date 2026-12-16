# New in this fork

What this fork has added to Notepadqq since the original project's last release, 2.1.1. Each item names where to
find it. The [pull requests](https://github.com/alpham8/notepadqq/pulls?q=is%3Apr+is%3Amerged) describe every change in
detail.

## Large files

* **Read-only viewer for large files.** Files from 100 MiB open in a viewer that reads only the lines on screen, and of
  a long line only the visible part. A 300 MB database dump opens in about half a second. It shows line numbers, lets
  you select and copy, and has its own find bar (`Ctrl+F`, `F3`, `Shift+F3`) and Go to Line (`Ctrl+G`).
  A bar above the file offers **Open for Editing**, which loads the whole file into the editor.
  Set the size in **Settings → Preferences → General → Show files read-only from a size of**; "never" turns the
  viewer off. Files in UTF-16 or UTF-32 always open in the editor.
* **Faster loading into the editor.** Large texts reach the editor in blocks: a 300 MB file loads in about 2 seconds
  instead of 7, with half the memory.

## Editing

* **Multiple cursors and column selection from the keyboard** (**Edit → Multiple Selections**):
  extend a column selection with `Alt+Shift+Arrow`, add a cursor above or below with `Ctrl+Alt+Up`/`Down`, split a
  selection into lines with `Alt+Shift+I`, select the next occurrence with `Alt+J` or all of them with
  `Ctrl+Alt+Shift+J`.
* **Comments:** **Edit → Toggle Comment** (`Ctrl+/`) and **Toggle Block Comment** (`Ctrl+Shift+Q`), in the comment
  syntax of the current language.
* **Line operations** (**Edit → Line Operations**): move lines up and down (`Ctrl+Shift+Up`/`Down`), join lines
  (`Ctrl+J`), besides duplicate, delete and transpose.
* **Matching tags** in HTML and XML are highlighted. Typing `(`, `[`, `{`, `"`, `'` or `` ` `` with text selected
  surrounds the selection instead of replacing it.
* **Format JSON** (`Ctrl+Alt+M`) and **Format XML** (`Ctrl+Alt+Shift+B`) in the **Edit** menu.
* **Bookmarks** (**Search → Bookmarks**): toggle with `Ctrl+F2`, jump with `F2` and `Shift+F2`, clear all with
  `Ctrl+Shift+F2`.
* **Macros** (**Macro** menu): record (`Ctrl+Shift+R`), play back (`Ctrl+Shift+P`), save, run several times, and give
  saved macros a shortcut.
* **Spell checking:** **View → Spell Check** underlines misspelled words; right-click one for suggestions or to add it
  to your dictionary. Choose the language in **View → Spelling Language**. It uses the Hunspell dictionaries installed
  on the system, such as `hunspell-en-us`.
* **`.editorconfig` files** are respected: indentation, tab width, line endings, encoding, final newline, trailing
  whitespace, and `max_line_length` as a column ruler.

## View

* **Indentation guides, wrap symbols and column rulers** (**View → Show Symbol**). Set the ruler columns in
  **Settings → Preferences → Appearance → Column rulers at**.
* **Clone a document to the other view** (**View → Move/Clone Current Document → Clone to Other View**): both views
  edit the same text.
* **Scroll by a line** without moving the cursor: `Ctrl+Up` and `Ctrl+Down`.
* **Hide the status bar or the tab bar** in the **Settings** menu.
* **Highlighting** for Apache, Nginx, NEON, Vue, GLSL, HLSL, Batch, Nix and GDScript, and Markdown highlighting in
  every theme.

## Files, tabs and sessions

* **Reopen closed tabs** (**File → Reopen Closed Tab**, `Ctrl+Alt+Shift+T`) and move tabs with
  `Ctrl+Shift+PgUp`/`PgDown`.
* **Reload files changed on disk automatically**, unless they have unsaved changes:
  **Settings → Preferences → General**. If the cursor is on the last line, it follows the end of the file, as for a
  log file.
* **Show hidden files in file dialogs:** **Settings → Preferences → General**.
* **Sessions:** the tabs of a session load when they are first shown, so a large session starts quickly. Open
  documents survive logout, reboot and crashes. Untitled tabs keep their names across restarts.
* **Encodings:** before saving characters that the file's encoding cannot represent, Notepadqq asks.

## Search

In the **Find** and **Replace** dialogs:

* **In selection** searches and replaces only in the selected text.
* **Count** counts the matches.
* The search reports when it wraps around the end of the file.
* The search mode and options are remembered.

## Printing and system

* **Printing** uses the desktop's print dialog, also from the Snap.
* **Saving as root:** Notepadqq refuses to run as root. To save a file you have no write access to, use
  **Retry as Root**; it asks for your password through polkit and saves with a small helper.
* **Usage statistics** have been removed: Notepadqq sends nothing anywhere.
* An **English translation file** gives correct plural forms in the English interface.
