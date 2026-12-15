<h1 align="center">Red Giant Universe 2026 - GPU Effects and Transitions Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Red Giant Universe 2026 - video effects plugins, motion graphics presets, film emulation looks, GPU transitions</i></p>

<p align="center"><img src="./assets/cover.png" alt="Red Giant Universe 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Open Install Guide</h2>

<p align="center">
  <a href="https://semyon487.github.io/red-giant-universe-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added 14 new motion graphics presets to the Generators and Text category, including three animated lower-third layouts and two countdown timers that expose duration controls directly in the Effect Controls panel.
* Improved GPU render throughput by roughly 22% on multi-layer timelines in Premiere Pro and DaVinci Resolve, measured on 4K ProRes 422 footage with three stacked Universe effects.
* Fixed a bug where the Halftone and Chromatic Aberration effects produced a black frame on export when applied to nested sequences longer than 10 minutes.
* Updated the film emulation looks to a new color science build, adding four stock profiles and correcting the highlight rolloff on the Kodak 2383 print emulation.
* Removed the legacy 32-bit host bridge and the deprecated Universe Transition "Flicker Cut", both of which are superseded by the 64-bit GPU pipeline.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2.1 | 2026-02-11 | Halftone export fix, 14 new motion presets, faster GPU renders |
| 2026.2 | 2026-01-20 | New film emulation build, four stock profiles, host bridge removal |
| 2026.1.2 | 2025-11-04 | Resolve 20 host profile, transition browser sort fix, license refresh |
| 2026.1.1 | 2025-10-08 | Effect Controls search filter, preset import fix, installer cleanup |
| 2026.1 | 2025-09-16 | First 2026 release, rebuilt GPU pipeline, 60+ refreshed effects |

## Core features
​
* Ships over 85 GPU-accelerated effects and transitions shared across Premiere Pro, After Effects, DaVinci Resolve, and Vegas Pro on Windows.
* Applies effects in real time through the host GPU pipeline, with per-effect render quality toggles for draft and final output.
* Provides drag-and-drop motion graphics presets for titles, lower thirds, transitions, and social-format framing.
* Includes a film emulation collection with stock, print, and grain profiles that map to standard color management workflows.
* Exposes a consistent Effect Controls layout so the same parameters behave identically across supported host applications.
* Supports preset export and import as .universe preset files for moving a custom look between machines.
* Handles 8-bit, 16-bit, and float project color depths where the host application supports them.
* Manages licensing through the Maxon App, including offline activation for workstations without network access.

## Migration from previous versions

Version 2026 rebuilds the effect render path around a 64-bit GPU pipeline, so projects saved with Universe 2025 or earlier effects load with the new implementations in place. Most parameter values carry over automatically, but the legacy Flicker Cut transition is gone and any timeline using it will report a missing effect. Custom presets saved as .universe files remain readable; presets stored only in the old in-app favorites folder are not carried forward, and the old settings directory under %APPDATA% is no longer read.

To upgrade, run the 2026.2.1 installer from the Maxon App while your host applications are closed, then reopen each host so it rebuilds its effect list. Before installing, copy your favorites folder from %APPDATA%\Red Giant\Universe\Presets to a backup location and re-import the .universe files through the Universe preset browser after the first launch. Projects with the removed transition should be duplicated and patched before you overwrite the originals.

## FAQ

### Do Universe effects render in place or through the host?

Effects are routed through the host application's GPU pipeline, which means preview quality depends on the host renderer setting rather than a separate Universe render queue. Final export always uses the full-quality path.

### Can I use one preset across Premiere Pro and Resolve?

Yes. Preset files exported as .universe are host-neutral and load in every supported application, though parameter ranges may clamp if a host project is set to a lower bit depth.

### How are licenses activated on a machine without internet access?
​
The Maxon App generates an offline activation request that you exchange for a license file, then apply on the workstation through the same App. Offline licenses can be renewed by repeating the exchange before expiry.

### Does the installer remove the 2025 version automatically?

No. The 2026 installer keeps the previous major version side by side unless you uninstall it first. Removing 2025 after confirming your projects load cleanly in 2026 is the safer order.

## Notes

Maxon, Red Giant, Universe, Adobe Premiere Pro, After Effects, DaVinci Resolve, and Vegas Pro are trademarks of their respective owners. This page is an informational release summary and is not published by Maxon.

<!-- m:9a2262fc56 -->

