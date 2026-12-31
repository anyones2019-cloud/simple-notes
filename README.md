# Notes

A small traditional notes app for Fedora Workstation (GNOME), Fedora Kinoite, and Bazzite (KDE Plasma).

Notes are ordinary `.txt` files in `~/Documents/Notes`. The app has no accounts and sends no telemetry. It checks for updates over HTTPS.

## Install

```bash
curl -fsSLo /tmp/install-notes.sh https://raw.githubusercontent.com/anyones2019-cloud/simple-notes/main/install-notes.sh && bash /tmp/install-notes.sh
```

No `sudo`. The installer adds a Notes entry to the app menu and a launcher at `~/.local/bin/notes`.

From an unpacked source folder:

```bash
bash install.sh
```

## Updates

Notes checks for a newer version when it starts, at most once a day, in the background. The window stays usable while that check runs. You can also choose **Help > Check for Updates**.

The check downloads `VERSION` from `https://raw.githubusercontent.com/anyones2019-cloud/simple-notes/main/VERSION` and compares version numbers. A newer version is never installed over a newer local copy, and Notes never downgrades.

If a newer version is available and **Install updates automatically** is off, Notes shows a dialog with **Update now** and **Later**. That setting is on by default. When it is on, Notes installs the newer version without asking and tells you afterwards.

An update downloads `install-notes.sh`, checks its SHA-256 against `SHA256SUMS` in the same repository, and runs the installer in your home folder. Notes and settings are kept. If the note on screen has unsaved changes, Notes asks you to save before the update starts. After a successful update, Notes offers to restart.

If the computer is offline, the automatic check stays quiet. Update downloads use HTTPS to `raw.githubusercontent.com` only.

## Uninstall and keep the notes

```bash
bash ~/.local/share/notes/uninstall.sh
```

## What it does

- Note list with search, and an editor
- File, Edit, View, and Help menus
- Toolbar buttons for New, Save, Save As, Import, Export, Email, and Print, with the name beside the icon
- Undo, Redo, Cut, Copy, Paste, Select All, Find, and Replace
- Word wrap, zoom, word count, and insert date and time
- Import `.txt` and `.md` files without overwriting existing notes
- Export PDF or plain text
- Email opens a compose window. The choice is remembered. Long notes are copied to the clipboard
- Print uses the normal print dialog
- Rename, and delete by moving the note to the trash
- Unsaved changes are marked, and the app asks before discarding them
- Check for updates, and install a newer version when you choose

## System libraries

The app uses Python 3, GTK 4, and the Python GTK bindings already provided by the desktop. It does not bundle a runtime.

Checked for this release from published package lists. Full Kinoite and Bazzite images were not downloaded.

- Fedora Workstation 45, the main target: the Workstation package groups install `gnome-shell` and `gnome-control-center`, and both require `gtk4`. The same groups install `orca`, which requires `python3-pyatspi`, which requires `python3-gobject`. A Fedora 45 GNOME live package capture lists `gtk4` 4.24.1, `python3-gobject` 3.58.0, `python3-cairo` 1.28.0, and `cups`.
- Fedora Kinoite 45: the published f45 manifests install `ibus-gtk4`, which requires `gtk4`; `firewall-config` and `orca`, which require `python3-gobject`; and `cups`.
- Bazzite 45 KDE (`bazzite` image `45.20261228`): the published package list includes `gtk4` 4.24.2, `python3-gobject` 3.58.1, `python3-cairo` 1.28.0, `cups`, and `xdg-utils`.

The Fedora 45 update `python3-gobject` 3.58.1 does not itself require `python3-cairo`. Notes uses `python3-cairo` to write PDF files. If that library is missing, `install.sh` stops and prints `sudo dnf install python3-cairo`. It does not install packages.

Icons are bundled with the app, so the toolbar does not depend on the GNOME or KDE icon theme.

## Limits

- Email opens the browser or the default mail app. You still press Send yourself.
- Very long notes cannot fit in a mail link, so the text is copied for pasting.
- Proton Mail, Gmail, and Outlook.com need to be signed in already in the browser.
- Printing needs a printer, or the print dialog's print-to-file choice.
- Imported Markdown files are stored as plain `.txt` notes.
- Update checks need a network connection. Notes otherwise works offline.
