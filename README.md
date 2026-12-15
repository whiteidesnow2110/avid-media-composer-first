<h1 align="center">Avid Media Composer First - Nonlinear Video Editing Software on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Avid Media Composer First - video editing software, timeline editing, footage import, media export, NLE for beginners</i></p>

<p align="center"><img src="./assets/cover.png" alt="Avid Media Composer First on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Download and Install</h2>

<p align="center">
  <a href="https://whiteidesnow2110.github.io/avid-media-composer-first/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added proxy workflow presets in the Project window so HD and 4K media can be linked to lower resolution proxies before cutting.
* Fixed a crash when dragging MXF OP1a clips from the Media tool into a sequence with mixed frame rates.
* Improved timeline scrubbing performance on long sequences by caching audio waveforms in the background.
* Removed the legacy QuickTime 32-bit exporter and replaced it with a 64-bit export path for MOV and MP4 output.
* Updated the bundled Avid Codec pack to version 2.6, adding decode support for additional H.265 camera files.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Proxy presets, 64-bit MOV export, MXF drag fix |
| 2026.1 | 2026-01-09 | Waveform caching, H.265 decode, timeline snap tuning |
| 2025.12 | 2025-11-21 | Bin column presets, audio punch-in fix, installer refresh |
| 2025.9 | 2025-09-30 | 4K playback tuning, title tool fixes, codec pack update |
| 2025.6 | 2025-06-12 | Sequence relink improvements, subtitle export, GPU check |

## Core features

* Imports footage from card media, MXF, MP4, MOV, and still image sequences through the Media tool.
* Cuts and trims clips on a single timeline with insert, overwrite, and lift functions.
* Supports proxy media linking so lower resolution files can stand in for full resolution sources.
* Exports sequences to MP4, MOV, and MXF using the built-in export dialog.
* Includes the Title tool for basic text overlays and lower thirds on the timeline.
* Provides audio track mixing with level adjustment and simple keyframe automation.
* Ships with the Avid Codec pack for decoding common camera formats on Windows.

## Migration from previous versions

Projects and bins created in earlier 2025.x releases open directly in 2026.x with no conversion step, and sequence settings carry over unchanged. The one behavior change to note is that the old 32-bit QuickTime exporter is gone, so any saved export preset that targeted it must be recreated against the new 64-bit MOV and MP4 path. User settings remain in the same Documents location, though startup and interface preferences are now stored in a separate file inside that folder.

Before upgrading, back up your Avid Projects folder and the Avid MediaFiles tree on the drive holding your media. Run the 2026.3 installer over the existing installation, then launch once so settings are migrated into the new preference file. Open a recent project and confirm that sequence settings and export presets match what you used before, recreating any preset that referenced the removed QuickTime exporter.

## FAQ

### Can I open a project created in a newer 2026.x build after downgrading?

No, because the 2026.3 preference and project schema is written forward. Keep a copy of the project folder before upgrading if you think you may need to roll back.

### What happens to sequences that use the removed QuickTime exporter?

They open normally, but any saved export preset pointing at that exporter disappears from the export dialog. Recreate the preset using the new 64-bit MOV or MP4 option.

### Does the proxy workflow change where media is stored?

No. Proxies are linked beside the original media as defined in your MediaFiles tree, and the link is recorded in the bin, not in the source clip files.

### How do I get the bundled codec pack updated without reinstalling?

The 2026.3 installer includes the updated codec pack and will refresh it when run over an existing install. A standalone codec update is not provided separately.

## Notes

Avid and Media Composer are trademarks of Avid Technology, Inc. This page describes the Windows release of Avid Media Composer First and is not affiliated with or endorsed by Avid Technology. Version numbers and dates reflect the published release schedule.

<!-- m:3b5c9af963 -->
