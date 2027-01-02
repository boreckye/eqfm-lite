# Version history – EQ File Manager

Newest version first. Up to 1.29.0 it is the history of the LITE edition. Download: [https://eqfm.flyasp.net](https://eqfm.flyasp.net/en/download).

## 1.33.1 – 2027-01-02

- Fixed: after the computer was restarted, the program forgot the panels' folders when it had only been hidden next to the clock.
  The folders, the sort order and the window's place are now saved as you work, not only when the program is closed.
- Fixed: PRO, Settings → File types: the fields for your own program and its arguments were so narrow that the path could not be seen.
- Fixed: after the picture window (F3) was resized, the old zoom stayed at its bottom for a while.

## 1.33.0 – 2027-01-01

- PRO: the window hidden next to the clock comes back with a combination of keys held at once (Ctrl+Alt+Q at first) instead of a
  sequence. Change it in Settings → Appearance with Change… and by pressing the keys; it works at once. The former default sequence
  Ctrl, Ctrl, E, Q is replaced by Ctrl+Alt+Q, your own one becomes a combination of the same keys.
- Fixed: a change of these keys took effect only after the program was started again.
- Settings → Appearance → Only one instance of the program (Windows): when the program is already running, starting it again only
  shows its window, even when it is hidden next to the clock. Off at first.

## 1.32.0 – 2026-12-29

- F3 shows pictures too, in a window of their own: zoom with the wheel, drag to move, the arrow keys show the next picture in the
  folder. They used to open as hex; that is now under the Hex button of the picture window, or the key 3.
- PRO: Settings → File types – choose by extension what F3 views and F4 edits a file with: the built-in viewer, a plugin, the default
  program of the system or a program of your own.

## 1.31.1 – 2026-12-29

- German: the keys have German names everywhere (Strg, Umschalt, Entf…) and the panel has a single name.
- Fixed: in Settings → Plugins → Plugins to download, the install button next to a long plugin name was cut off.
- The program has its own website: https://eqfm.flyasp.net (download, manual, version history, terms).

## 1.31.0 – 2026-12-29

- Minimizing to the tray (the × button, Alt+F4, minimizing) is now only in PRO, in the trial too. In LITE the window closes and
  minimizes as usual; the saved setting stays and comes back with a license.
- Mermaid diagrams in the Markdown preview (F3) are drawn only in PRO, in the trial too. LITE shows the text of the diagram
  instead.

## 1.30.1 – 2026-12-29

- PRO, Linux: F4 without an editor set opens the system's default text editor (it ended with an error before).
- PRO, Linux: the help, menus and settings no longer talk about Windows and Explorer; commands that Linux doesn't have are not
  shown.
- The list of licenses of the libraries used (About → Licenses) is complete; some were missing before.

## 1.30.0 – 2026-12-29

- LITE and PRO are now one program. For the first 30 days everybody has everything from PRO (some plugins only with a license),
  then the program stays free as LITE. Nothing is deleted: what only PRO has is switched off and comes back with a license.
  The settings of both LITE and PRO stay.
- The program offers and installs new versions of itself and of its plugins without a license too (can be turned off in
  Settings → Updates).
- LITE is now free for business use too, without permission and on any number of computers.
- Your own favourite places (the ★ button, Ctrl+H) are now only in PRO, in the trial too. LITE keeps Windows' folders in the
  menu; places you have saved are not deleted, only greyed out. A path can still be typed or pasted into the address bar.
- Fixed: the options of a plugin (Settings → Plugins → Options…) could not be scrolled in a smaller window, so the lower ones
  were not visible.
- Fixed: a click on a web or e-mail link in the Markdown window (F3) opens it in the browser or the mail program (nothing
  happened before).
- PRO: now for Linux too (x86_64), with the same license as for Windows.

## 1.29.0 – 2026-12-27

- New colour themes (Settings → Appearance): Blue (light with a blue bar), Graphite (neutral dark), Warm (cream light) and
  High contrast.
- The height of the rows in the panels can be chosen: compact (as before), medium or airy (Settings → Appearance).
- Each panel has its own summary at the bottom: the number of items, the marked ones and, new, the free space on the drive.
- The active panel is easier to spot: a coloured line above it, and the list of the other panel slightly dimmed. The keys
  F2–F8 at the bottom look like key caps, and Delete turns red under the mouse.
- Calmer panels: marked items have a green background and a stripe on the left (the whole row used to be red), only the
  icon of a folder is yellow, the attributes column shows only the attributes that are set, and the title bar and the menu
  form one band.
- A unified look of the main window: the drive buttons, the address and the search box are equally high, everything has the
  same rounding, and the icons between the panels are divided into groups by lines. In a low window all of these icons fit,
  and in a narrow window the search box gets shorter (its icon used to cover the Commands menu).
- Renaming in a panel (F2) no longer shifts the rows below the renamed item.
- The hint of "Minimize to the tray" (Settings → Appearance) also names the second way to quit the program:
  "Quit" after a right-click on the icon.

## 1.28.1 – 2026-12-27

- Fixed: a drive disconnected while the program runs (an image file, a USB drive) disappears from the drive bar, and a
  panel that was on it goes to drive C: instead of showing an error. A newly connected drive appears in the drive bar by
  itself, without restarting the program. The same goes for media put into or taken out of drives and card readers.

## 1.28.0 – 2026-12-27

- Hiding as an icon next to the clock (Settings → Look, Windows only): when it is on, minimizing the window hides it
  too, just like the × button and Alt+F4.
- Fixed: when you chose Files → Quit while an operation was running and then cancelled the question, the next click on ×
  closed the program instead of hiding it.

## 1.27.0 – 2026-12-27

- New (Settings → Look, Windows only): minimize to the system tray instead of closing. Turned on – the × button
  and Alt+F4 only hide the window as an icon next to the clock; only Files → Quit really closes the program.
  The window comes back with a click on the icon, or a chosen key sequence (works even without the window's
  focus), Ctrl, Ctrl, E, Q by default. Off by default.
- The "1" key in the viewer (F3) and the Markdown preview did not work on a Czech or Slovak keyboard (it
  switched to text / preview only elsewhere on the keyboard, where "1" is a "+" sign).

## 1.26.2 – 2026-12-25

- Minor fixes and performance tuning.

## 1.26.1 – 2026-12-24

- Minor fixes and performance tuning.

## 1.26.0 – 2026-12-20

- The program now starts also on a computer without OpenGL (Remote Desktop, a virtual machine, an old driver): when the window can't be opened, the program restarts itself with software rendering. It can also be forced by hand with the `--software` switch (e.g. in a shortcut).

## 1.25.0 – 2026-12-20

- EQ QuickScan: new choice **Save under another name…** in the question after a page (a small window to name the set; it offers the name mask you typed last time). The question after each page can be turned off in the scan settings (the scan is then saved right away); holding Shift when the scan starts shows it anyway.
- EQ QuickScan: the name of the scanned file can be set in the scan settings (placeholders {date} and {time}), e.g. MY_PREFIX_EQSCAN_{date}_{time}.
- The scanner button above the panel has a new icon (a scanner with its lid and a sheet).

## 1.24.0 – 2026-12-20

- EQ QuickScan: the scan settings are kept next to the file manager's settings (eqfm.ini) and move with them; the settings window can also pick a folder of your own.

## 1.23.0 – 2026-12-20

- EQ QuickScan (scanning): has its own settings instead of the Windows scan window – new command **Scan settings…** (resolution, colour, paper size, glass / document feeder); the scan then runs straight away. The Windows window can be turned on in the settings. A document feeder scans all its sheets at once.
- The plugins have new names: **EQ Rescue Disk** (was Rescue drive / EQ Záchranný disk) and **EQ QuickScan** (was Scan to folder / ScanToFolder) – in the Commands menu, in the plugin list and in their windows.

## 1.22.0 – 2026-12-20

- The **EQ Attr** plugin was removed (it is no longer offered for download). Changing file attributes stays in the program: Commands → Change attributes.

## 1.21.0 – 2026-12-19

- **Encrypted archives** (EQ Archiv 1.2): when packing into ZIP or 7z you can tick **Encrypt (AES-256)** and enter a password (twice); 7z also encrypts the file names (can be turned off in Settings → Plugins). An encrypted archive opens, extracts and tests after the password is entered. The program keeps the password in memory only until it exits and never saves it. Adding a file to an encrypted archive keeps it encrypted.
- An archive plugin can have its own options, shown in the program's look: in **Settings → Plugins** (defaults) and in the **Pack** dialog (for one archive). EQ Archiv 1.2 offers for 7z the method (LZMA2, PPMd, BZip2, Deflate), level, solid archive, number of threads and a filter for programs (.exe, .dll); for ZIP the method (Store, Deflate, BZip2) and level. The chosen compression is also used when adding to an archive and deleting from it.
- New commands **Extract…** (Alt+F9) and **Extract to subfolder** (Commands menu and the archive's context menu): extracts the whole archive under the cursor into the other panel's folder, or into a subfolder named after the archive. The target can be changed in the dialog; several marked archives are extracted as separate background jobs.

## 1.20.1 – 2026-12-19

- Minor fixes and performance tuning.

## 1.20.0 – 2026-12-19

- New command **Test archive** (Commands menu, Alt+Shift+F9): goes through all items of an archive and shows that it is fine, or lists the damaged ones. It works in an open archive and on the archive under the cursor; Esc cancels the test. It needs an archive plugin that can test.
- New command **Open as archive (by content)** (Commands menu, Ctrl+PageDown): a file with an unknown extension (a renamed archive, a self-extracting .exe) is offered to the archive plugins that can recognise an archive by its content; the first one that does opens it.
- Enter or a double-click on a file inside an archive extracts it to a temporary folder and opens it with its associated program. The temporary files are deleted at the next start of the program after one day.
- Files extracted from an archive get the date of the archive entry, even when the plugin does not set it itself.
- Archive plugins that have their own settings have a gear button in Settings → Plugins and a **Compression settings…** button in the Pack dialog (Alt+F5); plugins that can encrypt add the **Encrypt** option (the password is entered in the plugin's own window).
- Closing the password window of an archive plugin ends the extraction without an error.
- Windows of archive plugins (for example the password prompt) come to the front, and the program does not take it for frozen while they are open.
- EQ Archiv from plugin version 1.1 is the file eqarc.eqpa (the program's own plugin extension). The plugin package also contains eqarc.wcx64 for older programs; **from program version 1.50 only eqarc.eqpa** – programs older than 1.20 will then not use a newer EQ Archiv.

## 1.19.3 – 2026-12-19

- Minor fixes and performance tuning.

## 1.19.2 – 2026-12-19

- Minor fixes and performance tuning.

## 1.19.1 – 2026-12-19

- Minor fixes and performance tuning.

## 1.19.0 – 2026-12-19

- In the **Synchronize folders** window the settings can be saved as a **profile** (button Profiles → Save as profile…): both folders, the mode, the contents comparison and the masks. A profile is then chosen from the menu and the window switches to it and compares at once, so it is not limited to the folders of the panels. A profile is deleted with the bin button in the menu.
- When the program or a plugin crashes, a record is left for finding the cause (also after a crash that the program used to end silently). The message about a crashed plugin now says where the record is; the folder of records keeps only the last 20.

## 1.18.0 – 2026-12-19

- New **Folder synchronization** (Select → Synchronize folders…, Ctrl+Shift+F2): a window with a tree of both folders and their subfolders shows what is only on one side, what is newer and what differs, and suggests a copy direction for each row that you can change with one click. You can turn on comparing the file contents (not just date and size), skip files and folders by masks (for example `*.tmp;node_modules`) and choose mirroring, where the other side becomes exactly like the first. Deleting goes only to the Recycle Bin and always after a confirmation with the number of items. The synchronization runs in the background among the other operations.

## 1.17.0 – 2026-12-17

- New **View** menu: a panel can show **thumbnails** (Ctrl+Shift+F1) – photos, videos, PDFs and other files as previews from Windows, the same as in Explorer – and back the **list** (Ctrl+F2). Each panel remembers its view; arrows, marking, the mouse and F2 work in thumbnails too.
- F5 in an open archive with the cursor on ".." (right after opening the archive) no longer does nothing – the program tells you to select what to extract.

## 1.16.0 – 2026-12-16

- The file panel no longer jumps when an arrow key is held down, and no empty space appears below the last file – the list scrolls smoothly row by row.
- The rows in the panels are more compact (no gaps between rows) – more files fit on the screen.
- PgUp / PgDn move the cursor by a whole page of the panel (before: always 20 rows).

## 1.15.0 – 2026-12-15

- Minor fixes and performance tuning.

## 1.14.0 – 2026-12-15

- Minor fixes and performance tuning.

## 1.13.0 – 2026-12-15

- Minor fixes and performance tuning.

## 1.12.0 – 2026-12-15

- **A new look for the EQ Rescue USB plugin's window** – like the Settings window: the name with a description at the top, clear cards, buttons of the same size.

## 1.11.0 – 2026-12-15

- **A new look for the Settings window**: the pages in a side bar with icons, each page with a title and a short description, the options neatly in boxes, the OK / Cancel / Apply buttons the same size.
- **The Settings window can be resized** by dragging its bottom-right corner; in a smaller window the list of pages and the page scroll.

## 1.10.2 – 2026-12-15

- Minor fixes and performance tuning.

## 1.10.1 – 2026-12-15

- Minor fixes and performance tuning.

## 1.10.0 – 2026-12-14

- Minor fixes and performance tuning.

## 1.9.0 – 2026-12-14

- **Select menu** (between Files and Commands): **Clear selection**, **Invert selection**, **Select all with the same extension** (by the marked files, or the file under the cursor), **Compare files** and the new **Compare folders**. Invert selection and comparing files moved here from the bar between the panels.
- **Compare folders** (Shift+F2): in both panels it marks what the other panel lacks and files newer than the file of the same name in the other panel; files with the same date but a different size are marked in both. Subfolders are not compared. A summary is in the status line. Renaming stays on F2 and Shift+F6.
- **New keys**: Num * inverts the selection, Num − clears it.
- **A key held down** runs its command only once (e.g. F8 no longer opens the question again and again).
- **Dialog windows** have square corners like the start-up screen.
- **Fix**: in short windows (e.g. “You have the latest version”) the blue title bar reached past the window's edge.

## 1.8.0 – 2026-12-14

- **Right-click menu**: the commands of EQ File Manager have a title “EQ File Manager” at the top, the program's icon at each of them and a thick line under them – told apart from Windows' commands at a glance.
- **New plugin EQ 1Cloud** (to download): for folders that Windows synchronises (OneDrive, Dropbox, iCloud…). The commands **Always keep on this device**, **Free up space**, **Download** and **Cloud state…** (how many files are only in the cloud and how many on the computer) – in the Commands menu and, in a cloud folder, in the right-click menu too. The button with a cloud in the drive bar opens the OneDrive folder in the panel.

## 1.7.0 – 2026-12-14

- **Renaming right in the panel**: F2, Shift+F6 or another click on the name of the item that already has the cursor lets you edit the name right in the panel. Enter or a click elsewhere saves it, Esc leaves it. The window for renaming one item is gone.
- **Favourite places – one folder**: in **Add your own…** you can choose **One folder** (opens in the active panel) or **Both panels** (both switch, as before).
- **Favourite places – Recycle Bin**: the Recycle Bin is at the end of the menu; it opens in Explorer, where you can restore or empty it.

## 1.6.1 – 2026-12-14

- **Archives in the panels**: archives (ZIP, 7z, RAR and others that an installed plugin can open) have their own colour in the panels. In Settings → Appearance → **Archives in the panels** you can turn the highlighting off and choose another colour and font (normal, bold, italic).
- **OneDrive and other cloud folders**: files already downloaded to the computer have a green tick as in Explorer (before, a cloud on all of them). Folders show a cloud or a green tick by their state, as Explorer does.
- **Fix**: search and size calculation now go into OneDrive folders too (before, they skipped them).
- **Fix**: on a program error the window could freeze instead of showing the crash report.

## 1.6.0 – 2026-12-14

- **Program icon**: EQFileManager.exe has its own icon – in Explorer, in the Start menu, on a pinned taskbar button and in Task Manager (before, only on the open window). The file's properties show the program's name and version.
- **Invert selection**: a new icon on the bar between the panels – in the active panel, marked items are unmarked and the others marked.
- **Favourite places**: **Save both panels…** is now **Add your own…** – you can enter the name and the folders of the left and the right panel (filled in with the open ones).
- **Fix**: pasting or dropping files from a ZIP opened in Explorer occasionally made the program crash.

## 1.5.1 – 2026-12-13

- **Fix**: the help window (F1) was shifted to the left and its left part could not be seen. Long descriptions of the keyboard shortcuts now wrap.

## 1.5.0 – 2026-12-13

- **Favourite places**: the ★ button before the left panel's drives (or Ctrl+H) opens a menu of Windows' folders – Documents, Downloads, Pictures, Music, Videos – with their usual icons; the folder opens in the active panel. With **Save both panels…** you can save the folders of both panels under your own name; choosing it takes both panels back to them.

## 1.4.0 – 2026-12-13

- **Dragging out of the window**: files and folders from a panel can be dragged out of the window – into Explorer, onto the desktop, into an Outlook mail (as an attachment) and into other programs. They are copied; with Shift the other program moves them.

## 1.3.0 – 2026-12-13

- **Files from an archive opened in Explorer**: the content of a ZIP opened in Explorer (and e.g. Outlook attachments) can be dragged onto a panel or copied with Ctrl+C and pasted with Ctrl+V, like normal files. They are copied as a job with progress; files that are in the target already are asked about like when copying.

## 1.2.0 – 2026-12-13

- **Plugins separately**: the program's package has only the basic plugins EQ Archiv, EQ Docx and EQ Markdown. The others (EQ Atributy, ScanToFolder, EQ Záchranný disk) and new versions of all plugins are downloaded as zips from https://github.com/boreckye/eqfm-pro-updates/releases/tag/plugins.
- **A new plugin version from a zip**: Settings → Plugins → Install plugin… with the downloaded zip of a plugin that is installed already updates it (before, it said the plugin was installed). Files of the plugin that the new version doesn't have (e.g. its settings) stay.
- **Plugin versions**: Settings → Plugins shows each plugin's version. A plugin for a newer major version of the program (e.g. for 2.x) is neither loaded nor installed by an older program (1.x), which says why; a plugin for 1.x runs in 2.x too.

## 1.1.0 – 2026-12-13

- Minor fixes and performance tuning.

## 1.0.1 – 2026-12-13

- Moving the settings (Settings → Settings file) also takes the files that belong to the settings to the new folder.

## 1.0.0 – 2026-12-13

- **Plugins for the PRO edition**: a plugin made only for EQ File Manager PRO is neither loaded nor installed by the LITE edition; in Settings → Plugins it is labelled "EQ File Manager PRO only" and takes none of the 3 places.
