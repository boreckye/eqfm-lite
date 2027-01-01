# EQ File Manager – Manual

[Čeština](manual.cs.md)

EQ File Manager is a two-panel file manager for Windows: two folders side by side, everything at hand from the
keyboard, copying in the background, archives, file viewer, comparison, search and multi-rename.

There is one program and it is free. For the first 30 days it has everything from **PRO**, then it stays as **LITE** – for
business too, on any number of computers. [Trial, LITE and PRO](#trial-lite-and-pro) shows the difference; what only PRO has is
marked in this manual.

- [Installation and the first start](#installation-and-the-first-start)
- [Trial, LITE and PRO](#trial-lite-and-pro)
- [The window and the panels](#the-window-and-the-panels)
- [Copying, moving and deleting](#copying-moving-and-deleting)
- [Viewer (F3)](#viewer-f3)
- [Markdown and Word documents](#markdown-and-word-documents)
- [Comparing files](#comparing-files)
- [Synchronizing folders](#synchronizing-folders)
- [Search](#search)
- [Archives](#archives)
- [Multi-rename](#multi-rename)
- [More commands](#more-commands)
- [Settings](#settings)
- [Plugins](#plugins)
- [License](#license)
- [Updates](#updates)
- [Help and About](#help-and-about)
- [Problems and bug reports](#problems-and-bug-reports)

---

## Installation and the first start

1. Download `EQFileManager-<version>.zip` from the [download page](https://eqfm.flyasp.net/en/download).
2. Extract the **whole folder** anywhere (e.g. to `C:\Tools`) and run `EQFileManager.exe`. No installation and no
   administrator rights are needed.

The program is not digitally signed yet, so Windows may show "Windows protected your PC". Open the
**Properties** of the downloaded zip and tick **Unblock** before extracting, or click **More info** →
**Run anyway** in the warning. Each release lists the SHA-256 checksum of its zip; you can check your download
with `Get-FileHash .\EQFileManager-<version>.zip -Algorithm SHA256` in PowerShell.

Requirements: Windows 10 (version 1607 or later) or Windows 11, 64-bit (on Windows 11 on ARM it runs through the x64
emulation; Windows 7 and 8.1 are not supported) and graphics with OpenGL 2.0 (common graphics drivers have it).
Where it is missing, for example over Remote Desktop or in a virtual machine, the program starts with software rendering by itself.

At start the program shows its splash screen with the edition, the version and the days left of the trial, and with a license whom it is licensed to.
**Enter** or **OK** goes on.

![The splash screen at the first start: PRO trial and how many days are left](screenshots/en/splash.png)

Later versions come by themselves – see [Updates](#updates). If you have an older EQ File Manager LITE, extract the new version
over it; your settings stay.

### Linux

The Linux version is only PRO: it needs a **PRO license** and does not open without one (there is no trial and no LITE).
The license is the same as for Windows.

```
tar xzf eqfm-pro-<version>-linux-x86_64.tar.gz
cd eqfm-pro-<version>-linux-x86_64
./install.sh
```

1. Download `eqfm-pro-<version>-linux-x86_64.tar.gz` from the [download page](https://eqfm.flyasp.net/en/download#linux) and
   run the commands above. No administrator rights are needed: the program goes into `~/.local/share/eqfm`, with a link in
   `~/.local/bin` and an entry in the applications menu.
2. Start **EQ File Manager** from the applications menu, or run `EQFileManager` in a terminal, and enter the license. The
   settings and the license are kept in the program's folder.

Requirements: Linux x86_64 with glibc 2.28 or newer (`ldd --version` shows yours; e.g. Ubuntu 20.04, Debian 10, Fedora 29,
RHEL 8 and newer), a graphical session and OpenGL 2.0. Useful helpers: `xclip` or `wl-clipboard` for the clipboard, `zenity` or
`kdialog` for file dialogs, `curl` or `wget` for updates. On Fedora: `sudo dnf install xclip wl-clipboard zenity`.

What needs Windows is not there: minimizing to the tray, cloud file status, EQ PDF, EQ QuickScan, EQ 1Cloud, EQ Rescue Disk
and the plugins for USB drives. EQ Markdown Editor is there. To remove the program, delete `~/.local/share/eqfm` (your settings
and license are in it), `~/.local/bin/EQFileManager` and `~/.local/share/applications/eqfm.desktop`.

## Trial, LITE and PRO

The trial starts by itself with the first start and lasts **30 days**; there is nothing to register or pay. The window title,
the splash screen and About show how many days are left, and five days before the end the program reminds you once. Then it goes on
as **LITE**, free and without a time limit. **Nothing is deleted:** what only PRO has is switched off and comes back with a
license.

| | LITE (free) | PRO (trial, license) |
|---|---|---|
| Use | personal and business, any number of computers | by the license |
| Plugins on at once | at most 3 | any number |
| Plugins only for PRO | no | yes (some only with a license, not in the trial) |
| Your own favourite places (Ctrl+H) | no, only Windows' folders | yes, one folder or both panels |
| Your own keyboard shortcuts | no | yes |
| Preview in the other panel (Ctrl+Q) | no | yes |
| Your own programs for file types (F3 and F4) | no | yes |
| Mermaid diagrams in the Markdown preview | no, only their text | yes |
| Minimizing to the tray (Windows) | no | yes |
| Splash screen | at every start | can be turned off |
| New versions and plugins downloaded in the program | yes | yes |

Everything else – the panels, copying, viewer, archives, comparison, synchronization, search, multi-rename, colour themes – is
the same. Enter a PRO license in About (see [License](#license)); for a license, contact the author through
[Issues](https://github.com/boreckye/eqfm-pro-updates/issues).

## The window and the panels

![EQ File Manager – the website project on the left with two marked files, documents on the right](screenshots/en/main.png)

The window has two panels with a toolbar between them. The **active panel** has a coloured line above it and a
highlighted address bar (the left one in the picture), and the list of the other one is slightly dimmed; **Tab** switches between them. The
highlighted row is the **cursor**. **Marked** items (here `index.html` and `README.md`) have a green background and a stripe on
the left. Below each panel are the number of items, the number and size of the marked ones and the free space on the drive. Most commands work on the marked items, or on the item under the cursor when nothing is marked.

| Key | Action |
|-----|--------|
| ↑ ↓ PgUp PgDn Home End | move the cursor |
| Enter / double-click | open a folder or an archive; a file opens in its Windows program |
| Backspace | one level up |
| Tab | switch panels |
| Insert, Space | mark / unmark the item and move down |
| Ctrl+click, Shift+click | mark with the mouse; Shift = everything from the cursor to the item |
| Ctrl+A | mark all |
| F2, Shift+F6 | rename right in the panel (Enter saves, Esc cancels) |
| F3 | view the file |
| F4 / Shift+F4 | edit the file / create a new file |
| F5 / F6 | copy / move to the other panel |
| Alt+F5 | pack into an archive |
| F7 | new folder |
| F8, Delete | delete to the Recycle Bin (Shift+F8, Shift+Delete = permanently) |
| Ctrl+C / Ctrl+X / Ctrl+V | copy / cut / paste files through the clipboard (works with Explorer too, also out of an opened ZIP) |
| Ctrl+F / Alt+F7 | search / search definition |
| Ctrl+M | multi-rename |
| Ctrl+H | favourite places |
| Ctrl+F3 / F4 / F5 / F6 | sort by name / extension / date / size (again = reverse) |
| Ctrl+R | refresh the panels |
| Ctrl+F2 / Ctrl+Shift+F1 | show the panel as a list / thumbnails |
| Ctrl+Q | preview in the other panel (PRO only) |
| Shift+F2 | compare folders: marks what the other panel lacks or has older |
| Ctrl+Shift+F2 | synchronize folders |
| Ctrl+, | settings |
| F1 | help and About |

- **Address bar**: each part of the path is a link. Click into its empty part to type a path (Enter = go,
  Esc = back). Ctrl+V with the mouse over the address goes to a path from the clipboard; a path to a file opens
  its folder with the cursor on the file.
- **Drive buttons** above the address switch the panel to another drive.
- **Favourite places** (the button ★ before the left panel's drives, or **Ctrl+H**): Documents, Downloads,
  Pictures, Music and Videos open the folder in the active panel; the **Recycle Bin** opens in Explorer (restore
  or empty it there). **Add your own…** (PRO only) adds a place: **One folder** (opens in the active panel) or **Both
  panels** (a name and the folders of the left and the right panel; choosing it switches both). The folders are
  filled in with the open ones and can be changed. Saved places can be removed again (Remove ▸). In LITE they stay in the menu, greyed out.

  ![Favourite places: Windows' folders, the Recycle Bin and an own place for both panels](screenshots/en/places.png)

  ![Add your own…: one folder, or both panels](screenshots/en/place-add.png)
- **Columns**: click a column header to sort, drag its edge to change the width.
- **The bar between the panels**: drag it to change the widths of the panels (double-click = half and half).
  Its icons from the top: the other panel to the same folder, copy (F5), move (F6), pack (Alt+F5),
  new folder (F7), delete (F8).
- **Right mouse button** opens the Windows context menu (Open with, Send to, Properties, commands of other
  programs) with EQ File Manager's own commands at the top. Shift + right button shows the extended Windows
  commands.
- **Drag and drop**: drag items to the other panel or onto a folder – without a key they are copied, with Shift
  moved. Files from Explorer and other programs can be dropped onto a panel too – also straight out of a ZIP opened in Explorer. You always confirm first. And the other way: files dragged from a panel out of the window can be dropped into Explorer, onto the desktop or into an Outlook mail (as an attachment); with Shift the other program moves them.
- **Cloud files** (OneDrive and other clouds through Windows): a blue cloud at the end of the name = online only,
  a green check mark = downloaded, a solid green circle = always kept on this device. Folders show their
  state as in Explorer.
- **Archives** (ZIP, 7z and others that an installed plugin can open) have their own colour in the panels (in the
  picture `Reports-2026.zip`); the colour and the font can be changed in Settings → Appearance → Archives in the
  panels.
- **Automatic refresh**: a panel refreshes itself when files in its folder change, keeping the cursor and the
  marks.

### Panel view (menu View)

Each panel can show its contents in its own way and remembers it for the next start:

- **List** (Ctrl+F2) – rows with the columns Name, Size, Modified and Attributes.
- **Thumbnails** (Ctrl+Shift+F1) – a grid with previews of pictures, videos and documents as Windows shows them;
  other files and folders have an icon. The arrows move around the grid; marking, renaming (F2) and drag and drop
  work as in the list.

  ![The right panel with the Photos folder in the Thumbnails view](screenshots/en/thumbs.png)
- **Preview in the other panel** (Ctrl+Q) – instead of a folder the other panel shows the item under the cursor of
  the active panel and follows the cursor: a picture, text or hex as in the viewer (F3), a Markdown or Word document
  drawn by its plugin, the number of items of a folder. When another program saves the file, the preview refreshes
  itself. When the file has an editing plugin (e.g. EQ Markdown Editor), a button **Edit in …  F4** is at the top.
  Esc or Ctrl+Q again closes the preview. Only in PRO.

  ![Preview in the other panel: README.md with its diagram drawn on the right](screenshots/en/quickview.png)

### Colours and row height

**Settings → Appearance** has the themes Dark, Light, Like Windows, **Blue** (light with a blue bar), **Graphite** (neutral dark),
**Warm** (cream light) and **High contrast**. The **row height in the panels** can be compact, medium or airy.

![Settings → Appearance: colour themes and row height](screenshots/en/settings-themes.png)

![The same window in the light theme](screenshots/en/main-light.png)

![The same window in the blue theme with airy rows](screenshots/en/main-blue.png)

## Copying, moving and deleting

**F5** copies and **F6** moves the marked items (or the one under the cursor) to the folder of the other panel.
The program first asks where to – the other panel's folder is filled in and can be changed:

![F5 with two marked files: the question where to copy them](screenshots/en/copy.png)

- Copying, moving and deleting run **in the background**: you can keep working and start more operations. The
  list of running operations is above the status bar; Settings → Background operations sets how many run at
  once (the others wait in a queue).
- When a file of the same name already exists, the program asks: overwrite, skip, or save under another name.
  It never overwrites without asking.
- **F8** (or Delete) moves the items to the Recycle Bin, **Shift+F8** (Shift+Delete) deletes them permanently –
  always after a question.
- **F7** creates a folder, **Shift+F4** a new file.
- **F2** (or Shift+F6, or another click on the name of the item that already has the cursor) renames the item right
  in the panel: the name without its extension is selected, **Enter** or a click elsewhere saves the new name,
  **Esc** leaves it.

## Viewer (F3)

F3 shows the file under the cursor in a window of its own: text with syntax highlighting (HTML, JSON, XML, INI,
logs, Markdown, common programming languages) or hex for binary files. The file is read only where you look, so
even files of several GB open at once.

![The viewer with index.html: line numbers and syntax highlighting](screenshots/en/viewer.png)

The toolbar switches **Text** / **Hex**, **Wrap** and the encoding (Automatic by default). Keys: **1** text, **3** hex, **W** wrap lines, **Ctrl+F** / **F3** search, **Ctrl+C** copy
the selected text, **F5** reload, **Esc** close. The status bar shows the encoding, line endings, number of lines
and size.

**Pictures** (JPG, PNG, GIF, BMP, WebP, ICO; on Windows also HEIC, AVIF and TIFF when the system can read them) open in a picture
window, fitted to its size. The wheel or **+** and **-** zooms, dragging moves the picture, **F** or a double click switches between
fitting and 100 %. **←** and **→** show the previous and the next picture in the folder, **3** the content of the file as hex. Of an
animation only the first frame is shown.

![The picture window: a photo fitted to the window, its size, zoom and place in the folder at the bottom](screenshots/en/picture.png)

In PRO you can change what opens each type of file in [Settings → File types](#file-types).

## Markdown and Word documents

With the plugins **EQ Markdown** and **EQ Docx** (both come with the program) F3 shows documents formatted.

**Markdown** (`.md`): headings, lists, tables, links, code and, in PRO, **Mermaid diagrams** (flowchart, sequence, class,
state, pie, gantt…), drawn without a web browser; LITE shows the text of the diagram instead. A link to another `.md` file opens in the same window
(Backspace = back).

![Markdown preview of README.md with a Mermaid diagram and a table](screenshots/en/markdown.png)

Keys: **1** preview, **2** source, **F5** reload, **Backspace** back, **Esc** close.

**Word** (`.docx`): headings, paragraphs, bold and italic text, lists, tables, links, pictures, text boxes and
footnotes – without Microsoft Office. The exact page layout (columns, headers and footers, text flowing around
pictures) is not kept. The older `.doc` format (Word 97–2003) is not supported.

![A Word document: headings, a bulleted list, a table and italic text](screenshots/en/docx.png)

Keys: **F5** reload, **Esc** close.

## Comparing files

Put the cursor on a file in each panel (or mark two files in one panel) and choose
**Select → Compare files**. The files are shown side by side: changed lines are
highlighted, and so are the changed characters inside them.

![Comparison of site.json with its older copy: two changes, the changed characters highlighted](screenshots/en/compare.png)

- **Previous** / **Next** (F7 / F8) jump between the changes; the status bar shows which one you are on.
- The map on the right shows all changes – click it to go there.
- Whitespace, letter case and line endings can be ignored (the boxes at the top). **F5** reloads, **Esc** closes.
- An external comparison program (e.g. WinMerge) can be set in Settings → Comparison.

## Synchronizing folders

**Select → Synchronize folders…** (**Ctrl+Shift+F2**) compares the folder of the left panel with the folder of the right
panel, subfolders included, and helps you make their contents the same. The window is separate and you can keep using the
program meanwhile.

![Synchronizing the folders website and website-backup: seven files will be copied to the right](screenshots/en/sync.png)

- Each row shows the file or folder on both sides and an **arrow** with the direction of copying. The program proposes
  it itself (the newer file replaces the older one, what is missing is added); **click the arrow** to change it
  (right, left, nothing).
- The buttons above the list (**Only left**, **Only right**, **Left newer**, **Right newer**, **Differ**, **Same**)
  with the row counts hide and show the groups. Identical files are hidden.
- **Mode** decides what is proposed: *By date* deletes nothing, *Mirror →* makes the right folder an exact copy of
  the left one (what is extra on the right goes to the Recycle Bin) and *Mirror ←* the other way round.
- **Compare contents** reads the files instead of trusting date and size; files with the same contents then count as
  identical.
- **Leave out** skips files and folders by masks separated with a semicolon, for example `*.tmp;node_modules`.
- **Profiles** save the whole setup under a name: both folders, the mode, the contents comparison and the masks
  (Profiles → Save as profile…). Choose a profile from the Profiles menu and the window switches to it and compares;
  handy for folders you synchronize again and again (a backup, a website), without opening the folders in the panels
  first. The bin button next to a profile deletes it. When a folder of the profile is gone, the window says so and
  switches nothing.
- Double-click a row with two files (or right-click → Compare files) to open their comparison. **F5** compares the
  folders again, **Esc** closes the window.
- **Synchronize** runs the proposed steps as an ordinary background operation. Files that already exist on the other side are overwritten. Whatever is deleted goes **only to the
  Recycle Bin** and always after a confirmation with the number of items. Links (junctions, symlinks) are not
  followed. When it is done, the folders are compared again.

The window remembers the mode, the contents option and the masks for next time. Folders inside an archive, in
search results, or one inside the other cannot be synchronized.

## Search

Type into the search field in the top bar (**Ctrl+F**): part of a name (`invoice`) or masks (`*.txt;*.md`) and
press Enter. The search runs in the active panel's folder including subfolders; the results appear right in the
panel with their relative path, and the line above them says what was found and how many folders were searched.

![Search for "invoice" in Documents: a folder and twelve files in the panel](screenshots/en/search.png)

- Enter on a result goes to its folder with the cursor on the file.
- The results work like files in a folder: F3, F5, F6, F8, the context menu…
- Esc stops the search; another Esc (or Backspace, or the × on the right) returns to the folder.

**Alt+F7** (or the button at the right end of the search field) opens the **search definition**:

![The search definition: location, file contents, size, date modified, type and attributes](screenshots/en/search-definition.png)

- **Location**: subfolders too, how deep, masks to leave out (e.g. `*.tmp;~*`).
- **File contents**: text inside the files (UTF-8, Unicode and ANSI), match case, or files *not* containing it.
- **Size**: from – to, or a quick choice (< 100 kB, > 1 MB, > 100 MB, > 1 GB).
- **Date modified**: any time, recently (last days, week, month, year), or from – to.
- **Type and attributes**: files and folders, files only or folders only; hidden and system items; read-only
  only.
- **Defaults** clears all refinements; the line at the bottom shows how many are set.

## Archives

ZIP and 7z archives open like folders (**Enter**) – the archive becomes a part of the path in the address bar.
Inside you can view files (F3), extract them to the other panel (F5), add files (F5 / F6 into the open archive)
and delete them (F8).

![Inside the archive Reports-2026.zip](screenshots/en/archive.png)

**Alt+F5** packs the marked items into a new archive in the other panel: choose ZIP or 7z, whether to keep the
folders (paths), and whether to move the files into the archive (the originals then go to the Recycle Bin). If
the archive exists, the program offers to add to it.

![The Pack dialog: compression options and encryption](screenshots/en/pack.png)

The Pack dialog also offers the **compression options** of the chosen format (for 7z the method, level, solid
archive, threads and a filter for programs; for ZIP the method and level) – they apply to this archive only. The
defaults are set in **Settings → Plugins → Options…** (under EQ Archive).

![Settings → Plugins → Options: the default compression of ZIP and 7z](screenshots/en/settings-plugin-options.png)

**Encryption:** tick **Encrypt (AES-256)** and enter the password twice; 7z also encrypts the file names (can be
turned off in Settings → Plugins → Options). An encrypted archive asks for the password on **Enter**; then it can be
opened, extracted and tested. The program keeps the password in memory until it exits and never saves it – without
it the archive cannot be recovered. Adding a file to an encrypted archive keeps it encrypted.

**Alt+F9** (Commands → Extract…) extracts the whole archive under the cursor into the other panel, **Extract to
subfolder** into a folder named after the archive. **Alt+Shift+F9** tests the archive and shows damaged items.

Before an archive is changed, the program makes a backup copy next to it and removes it after success; if the
change fails, the archive is restored (Settings → Plugins → Back up an archive before changing it).

## Multi-rename

Mark the files and press **Ctrl+M** (or Files → Multi-rename…). The new name is made from a **mask**; the
preview at the bottom shows the current and the new name of every item.

![Multi-rename of nine photos with the mask Holiday-[C]: Holiday-1.jpg, Holiday-2.jpg…](screenshots/en/rename.png)

- **Name mask**: `[N]` the name without extension, `[E]` the extension, `[C]` a counter, `[P]` the folder the item
  is in, `[Y] [M] [D]` the date modified, `[h] [m] [s]` the time modified, `[N3]` the 3rd character, `[N2-5]`
  characters 2 to 5, `[N4-]` from the 4th on. The buttons under the mask insert them.
- **Find and replace** in the names (optionally matching case).
- **Letter case**: keep, lower, UPPER, First capital, Each Word.
- **Counter [C]**: start, step and number of digits (e.g. 3 digits = 001, 002…).

Renaming is possible only when there is no conflict (an invalid name, two items with the same name, a name that
already exists) – conflicts are shown in red. Nothing is ever overwritten, and **Files → Undo multi-rename**
reverts the last batch.

## More commands

- **Files → Change attributes…**: Read-only, Hidden, System, Ready for archiving, and the date and time modified
  of the marked items, optionally including the content of folders.
- **Commands → Command prompt / Windows Terminal**: a console in the active panel's folder, also as
  administrator.
- **Commands** also holds search, pack and extract, new folder, refresh panels, settings – and the commands of
  plugins.
- **Same folder in the other panel**: the icon with two folders at the top of the bar between the panels.
- **F4** opens the file in an editor – Notepad, or your own program set in Settings → Editor.
- Starting `EQFileManager.exe A B` opens folder A in the left panel and B in the right one.

## Settings

The gear icon at the bottom right (or **Ctrl+,**) opens Settings. Its pages are listed on the left; the window
gets bigger or smaller by dragging its bottom right corner.

- **Panel display**: remember the panels' folders, show hidden and system files, the extension in its own
  column, the attribute column.
- **Appearance**: the colour theme, the row height; the colour and the font of archives in the panels (normal, bold,
  italic), or no highlighting of archives. **Minimize to the tray** (PRO only, see below).
- **Background operations**: how many run at once, keep finished ones in the list.
- **Language**: English, Czech, Slovak, German – or your own translation (a file in the Languages folder).
- **Keys**: your own keyboard shortcuts (PRO only, see below).
- **Plugins**: see [Plugins](#plugins).
- **Updates**: see [Updates](#updates).
- **Comparison**: the built-in comparison or an external program.
- **Editor**: the program for F4.
- **File types**: what F3 and F4 open by extension (PRO only, see below).
- **Settings file**: where the settings are kept.

![Settings → Appearance: the start-up screen, minimizing to the tray, the keys to bring it back and only one instance](screenshots/en/settings-look.png)

**Minimize to the tray** (PRO on Windows only, off at first): the × button, Alt+F4 and minimizing only hide the window, and
the program stays as an icon next to the clock. Copying and other operations go on. The window comes back with a
click on the icon or with a combination of keys held at once (**Ctrl+Alt+Q** at first) that works from other programs too.
To change it, click **Change…**, press all the keys at once and release them. It needs 3 to 5 keys, Ctrl or Alt among them;
the right Alt doesn't count on keyboards where it types characters (AltGr).
While a program running as administrator is in front, the combination doesn't work; click the icon then. Files → Quit really closes the program, and so does "Quit" after a right click on the icon.

**Only one instance of the program** (Windows, off at first): when the program is already running, starting it again only shows
its window, even when it is hidden next to the clock. Folders given at the start (`EQFileManager.exe A B`) open in it. Running as
administrator counts separately.

The **start-up screen** can be turned off only in PRO: the program then opens straight away.

The settings are saved in `eqfm.ini` next to `EQFileManager.exe`, so the program is portable (e.g. on a USB
drive). If that folder is not writable (for example in Program Files), they go to `%AppData%\EQFileManager`.
Settings → Settings file moves them to your AppData or to a folder of your choice.

### Your own keyboard shortcuts

**Settings → Keys** lists the shortcuts of all commands of the program and of the plugins. **+** adds another shortcut to a command
(then press it), a click on a shortcut removes it, and **↺** restores the default. When another command already has the
shortcut, the program says so. The keys for moving and marking in the panel can't be changed. Only in PRO; LITE has the
default shortcuts.

![Settings → Keys: the commands and their shortcuts](screenshots/en/settings-keys.png)

### File types

**Settings → File types** decides what opens a file by its extension with F3 (view) and F4 (edit). **Add a file type** adds a rule;
write the extensions in it (for example `jpg, png`) and choose for each key:

- **Automatic**: the plugin for that extension, otherwise the built-in viewer or the editor from Settings → Editor.
- **Built-in viewer** (F3) or **Program from Settings → Editor** (F4): plugins are skipped.
- One of the installed **plugins**.
- **Default program of the system**: the same one as with Enter.
- **Another program**: the path of the program and, if needed, its arguments; `{1}` is the file.

When an extension is in more rules, the first one is used. Only in PRO; in LITE saved rules stay but are not used.

![Settings → File types: rules for pictures and for text files](screenshots/en/settings-types.png)

## Plugins

Plugins add features: opening archives, showing documents, extra commands. Every plugin runs in a process of its
own, so an error in a plugin does not bring the file manager down.

![Settings → Plugins: the plugins that come with the program, with what they do and their version](screenshots/en/settings-plugins.png)

**Settings → Plugins** lists every plugin with what it does, its version and its file. A plugin can be switched
**off** (it stays installed but is not used – takes effect with OK or Apply) or **uninstalled** (its files go to
the Recycle Bin). **Install plugin…** takes a plugin package (`.zip`) or a plugin file (`.wcx64`, `.wcx`, `.dll`,
`pluginst.inf`) – it works at once. Installing the zip of a plugin that is installed already **updates** it.
64-bit archive plugins for Total Commander (`.wcx64`) work too. The program's own plugins have the extension `.eqpa`
(archives); EQ Archive has it from plugin version 1.1, and its package also holds a `.wcx64` file for older programs –
**from program version 1.50 on, only the `.eqpa`** (programs older than 1.20 will not be able to use newer versions of
EQ Archive then).

The program comes with three plugins:

| Plugin | What it does |
|--------|--------------|
| **EQ Archive** | ZIP and 7z: open, extract, pack (compression options, AES-256 encryption), add, delete, test. |
| **EQ Markdown** | Preview of `.md` files, in PRO with Mermaid diagrams. |
| **EQ Docx** | Preview of Word documents (`.docx`) without Microsoft Office. |

More plugins are downloaded separately:

| Plugin | What it does |
|--------|--------------|
| **EQ QuickScan** | Scans a document with a scanner connected to Windows and saves it as a PDF into the panel's folder (the scanner button at the right end of the bar above each panel). |
| **EQ 1Cloud** | Cloud folders that Windows synchronises (OneDrive, Dropbox, iCloud…): keep on this device, free up space, download – for the marked files and folders. |
| **EQ Rescue Disk** | Creates a rescue USB drive of this computer with the Windows Recovery Environment – Startup Repair, System Restore or the command prompt start from it even when Windows won't. |
| **EQ Markdown Editor** | Writes Markdown with a live preview; F3 on a `.md` file shows the preview with Edit, F4 edits it at once. PRO only, in the trial too. |
| **EQ PDF** | PDF viewer (F3 on a `.pdf` file): thumbnails, bookmarks, search, copying text, printing. PRO only, in the trial too. |
| **EQ WBoot USB** | Makes a bootable USB drive from a Windows disk image (ISO). Windows only, only with a PRO license, not in the trial. |
| **EQ USB Repair** | Repairs USB drives that don't work (Commands → Repair USB drive…). Windows only, only with a PRO license, not in the trial – see below. |

These plugins are downloaded right in the program: **Settings → Plugins → Plugins to download**, **Load the plugin list**.

![Plugins to download: each with its version, what is new in it and the button Download and install](screenshots/en/catalog.png)

- **Download and install** installs a plugin; **Update to X** updates an installed one; "installed, the newest"
  needs nothing.
- Every plugin is checked before it is installed: the list is signed by the author and each downloaded plugin
  must match it exactly.
- The check for updates (see [Updates](#updates)) finds newer versions of the installed plugins too and offers
  them: **Update plugins**.
- Under a plugin to install or to update, the list says what is new in its version (in English).
- A plugin that doesn't run without a license says so in place of the button.

The free plugins can also be downloaded by hand as a zip from the release
[**plugins**](https://github.com/boreckye/eqfm-pro-updates/releases/tag/plugins).

**LITE** has at most **3 plugins on** at once (the line above the list says how many are on). To switch another one on, switch
one off first. PRO and the trial have no limit.

Every plugin says for which version of the program it is made: a plugin for 1.x runs in EQ File Manager 1.x and
newer; a plugin for a newer major version (e.g. 2.x) is neither loaded nor installed by an older program.

### EQ USB Repair

For a flash drive or USB disk that "doesn't work": Windows doesn't see it, it has no drive letter, shows RAW or
write protection, shows only a small part of its size (after a Linux or Android image was written to it), or it is
a fake with a false capacity. Start it from **Commands → Repair USB drive…** (it runs as administrator); it offers
removable USB drives, and USB hard disks only after you tick **Show USB hard disks too** – never the system disk or an internal disk.

- **Diagnosis** writes nothing: it says in one sentence what is wrong with the drive (offline, read-only, no drive
  letter, broken partition table, RAW, unreadable, write-protected) and shows the drive's USB ID (VID:PID), by which
  its controller chip and the maker's tools can be looked up.
- **Repairs that keep the data**: bring the drive online, clear its read-only attribute and the USB write block of
  Windows, give it a drive letter, restart the device.
- **Clean and format** (FAT32 also above 32 GB, exFAT, NTFS) – gives the drive its whole size back; the **thorough
  format** first overwrites the whole drive with zeros and counts the places that refuse writing. Every step that
  deletes data is confirmed on its own.
- **Tests**: a quick check whether the drive is genuine (a fake that says it is bigger), a full write-and-verify test
  with speeds, a read test that changes nothing. A fake drive can be formatted to its real size.
- **Rescue**: saves the whole drive into an image (`.vhd` or `.img`, unreadable places skipped). **Open an image…**
  attaches it read-only so you copy its files in the panel; **Rescue files from an image…** finds photos, documents,
  archives and videos even in an image without a file system. **Write an image onto a drive…** writes it back onto
  the same or another drive through EQ WBoot USB.

## License

A PRO license is a signed file (`.eqlic`). Enter it in **F1 → About →
Enter license…**: paste its whole text (from "EQ File Manager PRO license" to "signature: …") or **Load from
file…**. It takes effect at once and is kept as `eqfm.lic` next to `eqfm.ini` (and moves with the settings).
The license is checked on your computer and is not sent anywhere.

![About with a PRO license: whom it is licensed to, the number of computers and the versions](screenshots/en/about.png)

- About shows whom the program is licensed to, for how many computers and for which versions; the window title
  shows whom it is licensed to as well.
- A license is for one **major version**: "versions 1.x" covers every 1.x.x version. A new major version (2.0)
  needs a new license. The same license is for the Linux version too.
- Without a valid license the trial runs, or LITE when it has ended. On Linux the program does not open without a license.
- A license that was shared or published can be blocked by the author; the program then runs with the limits of
  LITE and says why.

## Updates

The program looks for a new version at every start and offers it with what is new (when there is none, nothing comes
up) – with a license, in the trial and in LITE. It is turned off in **Settings → Updates** ("Look for a new version at every
start"). By hand: **F1 → About → Check for updates**.

![Settings → Updates: the check at every start and the backup of the current version before an update](screenshots/en/settings-updates.png)

![The offer of a new version: which one is available, which one is installed, what is new and where the backup goes](screenshots/en/update.png)

- **Update and restart** downloads the new version, checks it and installs it; the program then starts again.
  **Later** leaves it for the next time.
- Every update is checked before it is installed: its announcement is signed by the author and the downloaded
  package must match it exactly. The settings, the license and your plugins stay; if anything fails, the
  previous version is put back.
- While operations (copy, move, delete) run, the update waits.
- Updates stay within the major version: a program 1.x gets every 1.x version, a new major version is only announced (it is
  installed when your license covers it).
- A program folder without write access (e.g. Program Files) gets a message instead: run the program as
  administrator, or download the new version by hand.
- **Backup**: before an update, the whole program folder (with the settings and plugins) is packed into a ZIP
  in the `Backup` folder next to the program; the last 5 backups are kept. It is turned off in Settings →
  Updates.

## Help and About

**F1** opens the help with all keyboard shortcuts:

![F1: the keyboard shortcuts](screenshots/en/help.png)

The **About** page shows the version, the trial or the license, **What's new** (the version history), the **Licenses** of the libraries
used, and information about the system – **Copy information** puts it on the clipboard for a bug report.

![About in the trial: how many days are left, the version and information about the system](screenshots/en/about-trial.png)

## Problems and bug reports

Report bugs and ideas in [Issues](https://github.com/boreckye/eqfm-pro-updates/issues); security issues **not**
publicly – see [SECURITY.md](../SECURITY.md).

Please add the information from **About → Copy information**. When the program runs into an error, it saves a crash record in
`%LocalAppData%\EQFileManager\crashes`; it stays only with you.

The program connects only to GitHub: it looks for updates, downloads them and plugins, and with a license it downloads the
list of blocked licenses. The check at start can be turned off in Settings → Updates. It sends nothing about you or your files.
