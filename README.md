<p align="center"><img src="images/icon.png" width="112" alt=""></p>

<h1 align="center">MC Maps</h1>

<p align="center">A world map for your Minecraft Java worlds. Runs on your PC, with no mod, no server and no account.</p>

<p align="center"><a href="../../releases/latest"><b>⬇ Download the latest version for Windows</b></a></p>

![Map of a sample world with saved places](images/karte.png)

## What MC Maps can do

- **Map of your world:** shows everything you have explored so far in the Overworld, the Nether and the End.
- **Finds your worlds automatically:** regular Minecraft worlds and instances from CurseForge, Modrinth, Prism and other launchers. A drive search finds the rest.
- **Save places:** double-click the map, enter a name, done. With icons, layers and favorites.
- **Navigation:** distance and direction to your places.
- **Mini-map:** press `Ctrl + Shift + M` to place a small map window over the game.
- **Teleport command:** right-click the map to copy the matching command.

<p align="center"><img src="images/mini-map.png" width="300" alt="Mini-map as a small window"></p>

> **Language:** The app itself is currently available in German only.

## Installation

1. Download `MC-Maps-Setup-….exe` from [Releases](../../releases/latest).
2. Run the file and follow the installer. Administrator rights are not required.
3. Open MC Maps. The world you played last is loaded automatically.

**Windows shows "Windows protected your PC"?** The app is not signed, so Windows does not know the publisher. Only download it from this page and compare the checksum before you run it (see below). If it does not match, do not run the file and delete it. If it matches, continue with "More info" → "Run anyway".

**Requirements:** Windows 10 or 11 (64-bit) and Java Edition worlds from Minecraft 1.18 or later. Bedrock worlds are not supported.

## Good to know

- Your position and new terrain appear as soon as Minecraft saves the world, that is, on autosave or when you pause with `Esc`.
- Large worlds take a while the first time you open them. After that, only changed areas are redrawn.
- The mini-map stays on top of the game when Minecraft runs in a window or in borderless mode.

## Privacy and security

- **No internet connection needed:** MC Maps sends nothing to the internet and downloads nothing. There are no ads, no statistics and no account. Only if you search a network drive yourself or open a world there does Windows access that drive.
- **Your worlds are only read**, never changed.
- **No login data:** To show player names, MC Maps only reads the name lists `usercache.json` and `usernamecache.json`, not the launcher's account file.
- **Stored locally:** Places, settings, world folders that were found and map images are kept in `%APPDATA%\mc-maps`. They stay there when you uninstall the app. To remove everything, delete this folder afterwards.

### Compare the checksum

The SHA-256 checksum is listed in the release notes of each version. In PowerShell:

```powershell
Get-FileHash "$HOME\Downloads\MC-Maps-Setup-2.1.0.exe"
```

## Report a problem

Please use [Issues](../../issues) and include the app version, your Minecraft version and a short description. Make sure your screenshots do not show private folder names or coordinates, and never upload the `%APPDATA%\mc-maps` folder.

## Terms

MC Maps is free of charge. The source code is not public. The [Terms of Use](TERMS.md) apply. Notices for the open-source components are in `THIRD-PARTY-LICENSES.txt` in the installation folder.

---

<sub>NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.</sub>
