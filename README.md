# EQ File Manager

A two-panel file manager for Windows – fast, portable, no installation.

**[Download the latest version](https://github.com/boreckye/eqfm-lite/releases/latest)** · [Manual](#manual) · [Version history](CHANGELOG.md)

![EQ File Manager – two panels](docs/screenshots/main.png)

## Features

- two panels, keyboard driven: F3 view, F4 edit, F5 copy, F6 move, F7 new folder, F8 delete
- copying and moving in the background; asks on conflicts, never overwrites or deletes without confirmation
- drag and drop between the panels and from Explorer; cloud file status (OneDrive) like in Explorer
- ZIP and 7z archives, file viewer, Markdown preview with Mermaid diagrams, Word document (.docx) preview, file comparison, search, multi-rename
- plugins (see [Plugins](#plugins)) with a plugin manager: install, uninstall, switch on and off; each runs in a separate process
- dark and light theme; English, Czech, Slovak and German

## Installation

1. Download `EQFileManager-<version>.zip` from [Releases](https://github.com/boreckye/eqfm-lite/releases/latest).
2. Extract the **whole folder** and run `EQFileManager.exe`. No installation and no administrator rights are needed.

Requirements: Windows 10 / 11 (64-bit) and graphics with OpenGL 2.0 (common graphics drivers have it; it may be missing over Remote Desktop or in a virtual machine).

The program is not digitally signed yet, so Windows may show "Windows protected your PC". Open the **Properties** of the downloaded zip and tick **Unblock** before extracting, or click **More info** → **Run anyway** in the warning. Each release lists the SHA-256 checksum of its zip; check your download with:

```powershell
Get-FileHash .\EQFileManager-0.0.39.zip -Algorithm SHA256
```

---

## Manual

### Panels

The window has two panels with a toolbar between them. The **active panel** has a highlighted address bar; **Tab** switches to the other one. Most commands work on the item under the cursor, or on all **marked** items when there are some.

| Key | Action |
|-----|--------|
| ↑ ↓ PgUp PgDn Home End | move the cursor |
| Enter / double click | open a folder or an archive; open a file in its program |
| Backspace | parent folder |
| Tab | switch panels |
| Insert, Space, Ctrl+click | mark / unmark an item |
| Ctrl+A | mark all |
| F2 | rename |
| F3 | view the file |
| F4 / Shift+F4 | edit the file / create a new file |
| F5 / F6 | copy / move to the other panel |
| Alt+F5 | pack into an archive |
| F7 | new folder |
| F8, Delete | delete to the Recycle Bin (Shift+F8, Shift+Delete = permanently) |
| Ctrl+C / Ctrl+X / Ctrl+V | copy / cut / paste files through the clipboard (works with Explorer) |
| Ctrl+F / Alt+F7 | search / search definition |
| Ctrl+M | multi-rename |
| Ctrl+F3 / F4 / F5 / F6 | sort by name / extension / date / size |
| Ctrl+R | refresh the panels (they also refresh by themselves when a folder changes) |
| F1 | About – version, what's new, licenses |

- **Address bar**: each part of the path is a link. Click into its empty part to type a path (Enter = go, Esc = back). Ctrl+V with the mouse over the address goes to a path from the clipboard; a path to a file opens its folder with the cursor on the file.
- **Columns**: click a column header to sort, drag its edge to change the width. Drag the toolbar between the panels to change their widths.
- **Right mouse button** opens the Windows context menu (Open with, Send to, Properties, extensions of other programs) with EQ File Manager's own commands at the top. Shift + right button shows the extended Windows commands.
- **Drag and drop**: drag items to the other panel or onto a folder – without a key they are copied, with Shift moved. Files from Explorer and other programs can be dropped onto a panel too. You always confirm the operation first.
- **Cloud files** (OneDrive and other clouds through Windows): a blue cloud at the end of the name = online only, a green check mark = downloaded, a solid green circle = always kept on this device.

### Viewer (F3)

F3 shows the file under the cursor in a separate window: text with syntax highlighting (JSON, XML, INI, logs, Markdown, common programming languages) or hex for binary files. The file is read only where you look, so even files of several GB open at once.

![Viewer](docs/screenshots/viewer.png)

Keys: **1** text, **3** hex, **W** wrap lines, **Ctrl+F** / **F3** search, **Ctrl+C** copy the selected text, **Esc** close. The encoding can be chosen in the toolbar.

### Markdown preview

F3 on a `.md` file opens a preview with headings, lists, tables, links and **Mermaid diagrams** (flowchart, sequence, class, state, pie, gantt…), drawn without a web browser. A link to another `.md` file opens in the same window (Backspace = back).

![Markdown preview with a Mermaid diagram](docs/screenshots/markdown.png)

Keys: **1** preview, **2** source, **F5** reload, **Esc** close.

### Word documents (.docx)

F3 on a `.docx` file shows the document in a readable form – headings, paragraphs, bold and italic text, bulleted and numbered lists, tables, links, pictures, text boxes and footnotes – without Microsoft Office. The exact page layout (columns, headers and footers, text flowing around pictures) is not kept. The older `.doc` format (Word 97–2003) is not supported yet.

Keys: **F5** reload, **Esc** close.

### File comparison

Put the cursor on a file in each panel (or mark two files) and click the **scales** icon in the toolbar between the panels. Changed lines are highlighted, and so are the changed characters inside them.

![File comparison](docs/screenshots/compare.png)

Keys: **F7** / **F8** previous / next change, **F5** reload, **Esc** close. The map on the right shows all changes – click it to jump there. Whitespace, letter case and line endings can be ignored. An external comparison program (e.g. WinMerge) can be set in Settings → Comparison.

### Search (Ctrl+F)

Type into the search field in the top bar: part of a name (`invoice`) or masks (`*.txt;*.md`). The search runs in the active panel's folder including subfolders, and the results appear right in the panel with their relative path.

![Search results in the panel](docs/screenshots/search.png)

- Enter on a result goes to its folder with the cursor on the file.
- The results work like files in a folder: F3, F5, F6, F8, context menu…
- Esc stops the search; another Esc (or Backspace) returns to the folder.
- **Alt+F7** (or the button next to the field) opens the **search definition**: excluded masks, subfolder depth, text inside files, size, modification date, files or folders only, hidden and read-only items.

### Archives

ZIP and 7z archives open like folders (Enter). Inside you can view files, extract them to the other panel (F5), add files (F5 / F6 into the open archive) and delete them (F8). **Alt+F5** packs the marked items into a new archive.

![Inside a ZIP archive](docs/screenshots/archive.png)

### Multi-rename (Ctrl+M)

Mark the files and press **Ctrl+M** (or Files → Multi-rename). Build the new name from a mask – `[N]` name, `[E]` extension, `[C]` counter, `[P]` folder, date and time, `[N2-5]` part of the name – and add find and replace or a change of letter case.

![Multi-rename](docs/screenshots/rename.png)

The preview shows every new name and any conflict (an invalid name, two items with the same name, a name that already exists); renaming is possible only when there is none. Nothing is ever overwritten, and **Files → Undo multi-rename** reverts the last batch.

### More commands

- **Files → Change attributes…**: Read-only, Hidden, System, Ready for archiving, and the modification date and time of the marked items, optionally including the content of folders.
- **Automatic refresh**: a panel refreshes itself when files in its folder are added, removed or changed by any program, keeping the cursor and the marks. Other programs can still rename, move or delete a folder above the one shown.
- **Same folder in the other panel**: the icon with two folders at the top of the toolbar between the panels opens the active panel's folder (or the same place inside an archive) in the other panel.
- **Commands**: Command Prompt and Windows Terminal in the active panel's folder (also as administrator), compare panels, pack, new folder, refresh, settings – and the commands of plugins.

### Settings

The gear icon at the bottom right (or **Ctrl+,**) opens Settings: language, theme, editor for F4, comparison program, plugins and more.

Settings are saved in `eqfm.ini` next to `EQFileManager.exe`, so the program is portable. If that folder is not writable (for example in Program Files), they go to `%AppData%\EQFileManager`. Settings → Settings file moves them to your AppData or to a folder of your choice.

---

## Plugins

Plugins go into the `Plugins` folder next to the program, each into its own subfolder with a `pluginst.inf` file. Every plugin runs in a separate process, so an error in a plugin does not bring the file manager down.

**Settings → Plugins** is a plugin manager: every plugin is listed with a description of what it does, the commands it adds and its file. **Install plugin…** takes a plugin package (`.zip`) or a plugin file (`.wcx64`, `.wcx`, `.dll`, `pluginst.inf`) and copies it into the `Plugins` folder – it works at once. A plugin can be switched off (it stays installed, but is not used) or uninstalled (its files go to the Recycle Bin). The splash screen lists the plugins loaded at start.

Supported kinds:

- **Archive plugins (WCX)** – open, browse, extract, pack, add to and delete from archives. 64-bit archive plugins for Total Commander (`.wcx64`) work too.
- **Viewer plugins** – a preview of files in the F3 window.
- **Command plugins** – commands in the Commands menu, optionally with a button in the drive bar.

Bundled plugins:

| Plugin | What it does |
|--------|--------------|
| **EQ Archiv** | ZIP and 7z: open, extract, pack, add, delete. Works in Total Commander too. |
| **EQ Markdown** | Preview of `.md` files including Mermaid diagrams. |
| **EQ Docx** | Preview of Word documents (`.docx`) without Microsoft Office. |
| **EQ Atributy** | Changes file attributes in a window of its own; also a template for writing command plugins. |
| **ScanToFolder** | Scans a document (any scanner with a Windows driver) and saves it as a PDF right into the panel's folder. |

---

## Bugs and ideas

Report bugs and ideas in [Issues](https://github.com/boreckye/eqfm-lite/issues). Security issues **not** publicly – see [SECURITY.md](SECURITY.md).

When the program runs into an error, it saves a crash record in `%LocalAppData%\EQFileManager\crashes`. Nothing is sent anywhere – the program does not connect to the network.

## License

The program is free of charge for private, non-commercial use. **Companies and other commercial use need the author's permission** – ask in [Issues](https://github.com/boreckye/eqfm-lite/issues). The source code is not public. Terms of use: [LICENSE](LICENSE). Third-party libraries and their licenses are listed in the `licenses` folder of the release package.
