<div align="center">

<img src="assets/banner-en.webp" alt="Ultima" width="100%">

[![Version](https://img.shields.io/github/v/release/taransacha-oss/ultima-releases?include_prereleases&style=flat-square&label=Version&color=e8833a)](https://github.com/taransacha-oss/ultima-releases/releases/tag/v1.0.0-beta.1)
[![Downloads](https://img.shields.io/github/downloads/taransacha-oss/ultima-releases/total?style=flat-square&label=Downloads&color=e8833a)](https://github.com/taransacha-oss/ultima-releases/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-e8833a?style=flat-square)

### [⬇ Download Ultima 1.0.0-beta.1 for Windows](https://github.com/taransacha-oss/ultima-releases/releases/download/v1.0.0-beta.1/UltimaSetup-1.0.0-beta.1-x64.exe)

[What's new](https://github.com/taransacha-oss/ultima-releases/releases/tag/v1.0.0-beta.1)

**English** · [Русский](README.ru.md)

</div>

> [!NOTE]
> This is a test build: version 1.0 comes after testing. [Tell us](https://github.com/taransacha-oss/ultima-releases/issues) if something doesn’t work. The build updates itself to the next ones and then to 1.0.

Ultima watches, cleans, speeds up and repairs Windows PCs. It replaces a handful of separate utilities, is free and shows no ads. There is no account to create, and your data stays on your PC.

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/monitor-en-dark.webp"><img src="assets/monitor-en-light.webp" alt="Live monitoring"></picture>
      <br><b>Live monitoring</b><br>Load, temperatures, fans and network, plus a month of history with the apps behind every spike.
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/gpu-en-dark.webp"><img src="assets/gpu-en-light.webp" alt="Hardware in detail"></picture>
      <br><b>Hardware in detail</b><br>CPU, motherboard, memory and graphics card down to clocks, timings and sensors.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/library-en-dark.webp"><img src="assets/library-en-light.webp" alt="App catalog"></picture>
      <br><b>App catalog</b><br>More than 300 apps and all of winget. Fill the cart and install everything in one go.
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/drivers-en-dark.webp"><img src="assets/drivers-en-light.webp" alt="Driver updates"></picture>
      <br><b>Driver updates</b><br>New drivers from Windows Update and NVIDIA only, with a way back to the previous version.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/space-en-dark.webp"><img src="assets/space-en-light.webp" alt="Disk map"></picture>
      <br><b>Disk map</b><br>See what takes up space, then remove junk, duplicates and old downloads.
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/bench-en-dark.webp"><img src="assets/bench-en-light.webp" alt="Benchmarks"></picture>
      <br><b>Benchmarks</b><br>CPU, memory, disk and a 3D scene, one total score and a stability test.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/memory-en-dark.webp"><img src="assets/memory-en-light.webp" alt="Memory cleaning"></picture>
      <br><b>Memory cleaning</b><br>With one button, or automatically when memory is almost full.
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/fix-en-dark.webp"><img src="assets/fix-en-light.webp" alt="Quick fixes"></picture>
      <br><b>Quick fixes</b><br>Internet, sound, printer, updates. You see every step before it runs.
    </td>
  </tr>
</table>

**Also inside:** a one-button PC check, what slows Windows down, startup apps, fewer ads and less tracking in Windows, FPS over the game, game compression to save disk space, blue screen causes in plain words, a shutdown timer, a desktop widget, folder backup and moving to a new PC.

**Every change can be undone.** Ultima keeps a log of what it changed and restores any of it in “Restore settings”.

## Install

1. Download the installer. There is no test build for ARM laptops yet.
2. Run it. Ultima has no paid signature, so Windows may warn about an unknown publisher: choose **More info → Run anyway**.
3. Press **Check your PC** on the home page.

You need Windows 10 (1809 or later) or Windows 11. The app speaks English, Russian and Ukrainian, and updates itself with your consent.

## Good to know

<details>
<summary>Ultima doesn’t start and Windows mentions Smart App Control</summary>

Smart App Control in Windows 11 blocks unsigned apps and makes no exceptions. You can only turn it off for all apps: Windows Security → App & browser control. The latest Windows updates let you turn it back on later.
</details>

<details>
<summary>How to check the downloaded file</summary>

Next to every installer in [Releases](https://github.com/taransacha-oss/ultima-releases/releases/tag/v1.0.0-beta.1) there is a `.sha256` file. Compare it with the result of this PowerShell command:

```powershell
Get-FileHash .\UltimaSetup-1.0.0-beta.1-x64.exe
```

Updates inside the app are also checked against the developer’s signature.
</details>

<details>
<summary>What the sensor driver is for</summary>

Motherboard temperatures and fan control need the free [PawnIO](https://pawnio.eu) driver. The installer offers it as an option, and Ultima works without it too.
</details>

<details>
<summary>Is the source code open?</summary>

Not at the moment. This repository holds the installers and release notes.
</details>

**Something is wrong or missing?** [Open an issue](https://github.com/taransacha-oss/ultima-releases/issues). In the app, Settings → Report a bug prepares a report without personal data.
