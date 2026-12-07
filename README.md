# Gorbasoft Space Explorer

See where your disk space has gone, what has changed, and what is safe to remove. Space Explorer works on local drives, folders, network shares and NAS devices, and has a media manager for films and TV kept across several shares.

This repository holds releases only. The installer is attached to each release on the [Releases page](../../releases).

> [!WARNING]
> **Please read before installing.**
>
> - **Not code-signed.** Windows SmartScreen will warn you when you run the installer. To go ahead, choose **More info**, then **Run anyway**.
> - **Experimental.** Space Explorer is still under development. Expect rough edges and changes between versions.
> - **No warranty. Use it at your own risk.** It can remove files when you ask it to; check what you choose before you confirm.
> - **Also in the Microsoft Store.** Search for *Gorbasoft Space Explorer*. The Store version can lag behind the releases here while each update is certified.
>
> Support: [info@gorbasoft.com](mailto:info@gorbasoft.com) · Website: <https://gorbasoft.com/space-explorer>

## Features

- **Scan** drives, folders and network shares, with folders listed largest first and totals that fill in as the scan runs.
- **Treemap** and **statistics** by file type, so the biggest things stand out.
- **Duplicates**: finds identical files by comparing their contents, and checks each copy byte by byte again before removing it.
- **Changes over time**: save a scan and compare it later to see what grew.
- **Cleanup suggestions** and safe removal through the Recycle Bin where there is one.
- **Bulk rename** with a preview of every new name before anything changes.
- **Media manager**: catalogues films and TV across shares, checks Plex, Jellyfin, Emby, Sonarr, Radarr and Lidarr against the storage they use, and converts video to H.265 to save space (using FFmpeg, which the app can help you install).
- **Storage history** and a **storage map** of your disks and shares.
- An optional Explorer right-click menu, light and dark themes, and a command-line scanner.

Scan data stays on your PC. Space Explorer only reads from your media services and download clients; it never changes them.

## Download and install

1. Open the [Releases page](../../releases) and download `GorbasoftSpaceExplorer-Setup.msi` from the latest release.
2. Run it. When SmartScreen warns you, choose **More info**, then **Run anyway**.
3. Read the notice, accept the licence and finish the installer. Space Explorer installs for your user account only, so it does not need administrator rights.

To remove it, use **Settings, Apps, Installed apps** in Windows.

## System requirements

- Windows 10 or Windows 11, 64-bit (x64).
- No separate .NET install is needed; the app carries its own.
- FFmpeg only if you want to convert video to H.265.

## Licence

Space Explorer is **free for noncommercial use** under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). In short: you may use it for personal, hobby, research, educational, charitable and other noncommercial purposes. Commercial use needs a separate licence from Gorbasoft: ask at [info@gorbasoft.com](mailto:info@gorbasoft.com). This summary is for convenience only; the full terms in [LICENSE.md](LICENSE.md) are what apply.

The source code is not published here.

## Support

Email [info@gorbasoft.com](mailto:info@gorbasoft.com), or visit <https://gorbasoft.com/space-explorer>.

## Buy us a coffee

It's free for noncommercial use. If it saves you some time, a coffee on [Ko-fi](https://ko-fi.com/gorbasoft) helps fund the next release.
