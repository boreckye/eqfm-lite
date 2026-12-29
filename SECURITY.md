# Security Policy

EQ File Manager is a file manager: it copies, moves and deletes files, extracts archives and loads plugins. A bug in it can destroy or expose data, so security reports are welcome and taken seriously.

## Supported versions

Only the **latest released version** gets fixes (see [CHANGELOG.md](CHANGELOG.md)). A fix comes out as a new version, older versions are not patched.

## Reporting a vulnerability

**Please do not open a public issue.** Report it privately through GitHub: the **Security** tab of this repository → **Report a vulnerability**. Only the maintainer sees the report.

Please include:

- the version (About window, or the name of the downloaded zip) and the Windows version
- what happens and how to reproduce it: steps, and a sample file or archive if it is needed
- what an attacker gains (data written outside a folder, a file overwritten, code run…)

The program writes crash reports to `%LocalAppData%\EQFileManager\crashes`. The `.dmp` file may contain parts of memory such as paths and file names; attach it only if you are fine with that.

## What to expect

This is a project maintained by one person in their spare time. There is **no guaranteed response time and no guarantee of a fix** – every report is read and dealt with as time allows.

- a confirmed vulnerability is fixed in a new version when possible, noted in the changelog, with credit for you if you want it
- when a report is not considered a vulnerability, you get an explanation why

## Scope

In scope, for example:

- writing outside the target folder when copying, moving or extracting (e.g. `..` paths in an archive)
- overwriting or deleting files without the confirmation the program normally asks for
- loading a DLL from outside a plugin's own folder, or plugin settings (`pluginst.inf`) that make the program run something else
- a crafted file or archive that crashes the program in a way that can be exploited, or makes it hang for good
- disclosure of file contents or paths to other programs or users

Out of scope:

- third-party plugins (`.wcx64` archive plugins and others): report those to their authors – EQ File Manager runs them in a separate process, but whatever a plugin does inside it is the plugin's code
- an attacker who can already write to the program's folder, its `Plugins` folder or the user's profile – such a person can run code anyway
- the program running as administrator because the user started it that way

## Network

The program connects only to GitHub (`github.com/boreckye/eqfm-pro-updates` and the servers GitHub downloads from):

- at the start it looks for a new version of the program and of the installed plugins (can be switched off in Settings → Updates)
- with a PRO license it also downloads the list of blocked licenses at the start; the license itself is checked on the computer and is not sent anywhere
- it downloads a new version, the list of plugins or a plugin when you ask for it

The announcement of a version and the plugin list are signed, and each downloaded package is checked against them before it is installed. The program sends no data about you, your files or your use of it. Plugins may connect to other services as part of what they do.
