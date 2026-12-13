# Version history – EQ File Manager LITE

Newest version first. Download: [Releases](https://github.com/boreckye/eqfm-lite/releases).

## 1.2.0 – 2026-12-13

- **Plugins separately**: the program's package has only the basic plugins EQ Archiv, EQ Docx and EQ Markdown. The others (EQ Atributy, ScanToFolder, EQ Záchranný disk) and new versions of all plugins are downloaded as zips from https://github.com/boreckye/eqfm-lite/releases/tag/plugins.
- **A new plugin version from a zip**: Settings → Plugins → Install plugin… with the downloaded zip of a plugin that is installed already updates it (before, it said the plugin was installed). Files of the plugin that the new version doesn't have (e.g. its settings) stay.
- **Plugin versions**: Settings → Plugins shows each plugin's version. A plugin for a newer major version of the program (e.g. for 2.x) is neither loaded nor installed by an older program (1.x), which says why; a plugin for 1.x runs in 2.x too.

## 1.1.0 – 2026-12-13

- The settings file (eqfm.ini) has a new section `[aktualizace]` for the automatic updates of the PRO edition; LITE doesn't use it.

## 1.0.1 – 2026-12-13

- Moving the settings (Settings → Settings file) also takes the files that belong to the settings to the new folder.

## 1.0.0 – 2026-12-13

- **Version numbers**: from 1.0.0 on, a release raises the middle number (1.0.0 → 1.1.0), small fixes the last one (1.1.0 → 1.1.1).
- **Plugins for the PRO edition**: a plugin marked with `edition=pro` in its pluginst.inf is neither loaded nor installed by the LITE edition; in Settings → Plugins it is labelled "EQ File Manager PRO only" and takes none of the 3 places.

## 0.0.46 – 2026-12-12

- **Splash screen**: a sharp rectangle with a thin border – no shadow band around it and no rounded corners.
- The splash screen shows the terms of use: free for personal, non-commercial use.
- The window title shows the program's version too (e.g. "EQ File Manager LITE 0.0.46").

## 0.0.45 – 2026-12-12

- **LITE edition**: the program is now called EQ File Manager LITE (window title, About, splash screen). Up to 3 plugins can be enabled at a time – bundled ones as well as third-party plugins; choose which in Settings → Plugins (it shows how many are enabled). If there are more, the most useful ones stay enabled (archives, Markdown, Word) and the others are disabled with the label "off – over the LITE edition limit"; to enable another one, disable one of the enabled plugins first.
