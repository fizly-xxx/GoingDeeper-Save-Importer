# Going Deeper: Save Importer

An unofficial Android mod that adds a way to import exported worlds back
into **Going Deeper**.

[**Download the latest
release**](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases/latest)
· [Report a
problem](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/issues)

**Languages:** [English](README.md) · [Русский](README.ru.md) ·
[Português](README.pt.md) · [Español](README.es.md)

------------------------------------------------------------------------

## What it does

Going Deeper lets you export your worlds, but it does not provide a
built-in option to import them back. This mod adds a file picker to the
**About** button in the game's Settings menu.

### Features

-   Import exported world backups into their corresponding in-game save
    slots.
-   Automatically remove the `gd_save_` prefix added by the game during
    export.
-   Accept files that already have the internal save filename (without
    the prefix).
-   Remove repeated `gd_save_` prefixes at the beginning of a filename.
-   Trim leading and trailing spaces from filenames.

## How to import a world

1.  Export your world from Going Deeper, or copy an existing backup to
    your device.
2.  Open the game and go to **Settings**.
3.  Tap **About**.
4.  Select the `.bin` save file in the Android file picker. **Do not
    rename the file first.**
5.  Wait for the `Imported: ...` confirmation.
6.  Open the imported world from the game's **Load** menu.

The mod writes the save to its corresponding slot. It does not open the
world automatically.

### Supported filename examples

  Save type            Exported filename         Name used by the game
  -------------------- ------------------------- -----------------------
  Campaign             `gd_save_su_sa_ca.bin`    `su_sa_ca.bin`
  Survival             `gd_save_su_sa_su.bin`    `su_sa_su.bin`
  Sandbox --- slot 1   `gd_save_su_sa_sa1.bin`   `su_sa_sa1.bin`
  Sandbox --- slot 2   `gd_save_su_sa_sa2.bin`   `su_sa_sa2.bin`
  Sandbox --- slot 3   `gd_save_su_sa_sa3.bin`   `su_sa_sa3.bin`
  Mission save         `gd_save_su_sa_m?.bin`    `su_sa_m?.bin`

The `?` in the mission filename represents the mission-specific slot
identifier. Select the filename produced by the game; you do not need to
edit it.

Files that already use the internal filename (for example,
`su_sa_ca.bin`) are also accepted.

> **Important:** Importing a world replaces the existing save in the
> matching slot. Export the current world first if you want to keep a
> backup.

## Installation

The game is distributed as split APKs, so the mod is provided as an
`.apks` package.

1.  Download the latest `.apks` file from [GitHub
    Releases](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases/latest).
2.  Install a split-APK installer, such as
    [SAI](https://github.com/Aefyr/SAI) or [App
    Manager](https://github.com/MuntashirAkon/AppManager).
3.  Open the installer, select the downloaded `.apks` package, and
    complete the installation.
4.  Launch Going Deeper and follow the import steps above.

## Compatibility

-   Platform: Android
-   Game version: **Going Deeper 0.9.1** (latest published build)
-   Package format: `.apks` (split APK package)

Check the release notes for version-specific updates.

## Repository contents

This repository contains the save-import patch files and documentation.
Ready-to-install builds are published separately in
[Releases](https://github.com/fizly-xxx/GoingDeeper-Save-Importer/releases).

## Disclaimer

This is an unofficial community project and is not affiliated with or
endorsed by the developer of Going Deeper. Going Deeper and its original
content belong to their respective rights holder.
