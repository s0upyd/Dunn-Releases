# Dunn releases

Install files and updates for **Dunn**, a Windows task tracker where a task is only done when it is actually done.

This repository only holds releases. The source code is private.

## Install

1. Open the [latest release](https://github.com/s0upyd/Dunn-Releases/releases/latest).
2. Download **`Dunn.App-win-Portable.zip`**.
3. Extract it to a folder you can write to, for example `%LocalAppData%\Programs\Dunn`.
4. Run **`Dunn.exe`** from that folder.

`Dunn.App-win-Setup.exe` is also attached to each release. It installs per-user without admin rights, if your machine allows running installers.

**Requirements:** Windows 10 or 11, 64-bit, with the Microsoft Edge WebView2 Runtime (included with Windows 11). The .NET runtime is bundled.

## Updates

Dunn checks this repository for a new release each time it starts and downloads it in the background. When it's ready, a **Restart to update** button appears in the sidebar. If you don't restart, the update is applied the next time Dunn starts.

## Your data

Tasks are stored on your machine in `%LocalAppData%\Dunn\`, separate from the app folder, so updating or re-extracting the app keeps your data. The database is encrypted with a key protected by your Windows account.

To uninstall, delete the app folder. To also remove your data, delete `%LocalAppData%\Dunn\`.
