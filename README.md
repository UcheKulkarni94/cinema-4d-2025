<h1 align="center">Cinema 4d 2025 - 3D Modeling and Animation Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-dc2626?style=flat&labelColor=555" alt="Version 2026"></p>
​
<p align="center"><i>Cinema 4d 2025 - 3D animation software, motion graphics, scene rendering, modeling tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cinema 4d 2025 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows Installer</h2>

<p align="center">
  <a href="https://uchekulkarni94.github.io/cinema-4d-2025/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added Redshift CPU rendering as a selectable option in the Render Settings dropdown, removing the GPU-only requirement for final frames.
* Fixed a crash in the Character Definition rig when baking IK chains with more than 40 joints on Windows 10.
* Improved viewport playback performance for scenes above 5 million polygons through a rewritten display cache.
* Removed the legacy Picture Viewer gamma override from Preferences, with existing values now read from the project Color Management settings.
* Added USD 24.08 export support, including material variant sets and camera frustum export to `.usdz`.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2025.4.2 | 2025-11-18 | Redshift CPU option, USD 24.08 export, IK bake crash fix |
| 2025.4.1 | 2025-09-30 | Viewport cache rewrite, gamma override removed, Alembic fixes |
| 2025.3.0 | 2025-07-15 | Simulation node presets, MoGraph cloner speedup, color management UI |
| 2025.2.3 | 2025-05-27 | Character rig fixes, FBX round-trip corrections, startup time |
| 2025.1.0 | 2025-04-08 | New Take Manager layout, OCIO 2.3, Python 3.11 runtime |

## Core features

* Builds polygon, subdivision and procedural geometry with the standard modeling toolset.
* Animates objects using keyframe tracks, Motion Clips and the Timeline with F-curve editing.
* Rigs characters through the Character Definition system and joint-based IK chains.
* Generates motion graphics with MoGraph cloners, effectors and the Fields system.
* Renders stills and sequences through the standard renderer, Physical renderer and external engines.
* Exchanges scenes with other applications via FBX, Alembic, USD and OBJ import and export.
* Extends scene logic with Python 3.11 scripting and the Cinema 4D SDK.
* Manages color workflows through OCIO-based color management in project settings.

## Migration from previous versions

Scenes saved in earlier releases open in Cinema 4D 2025, but projects containing the legacy Picture Viewer gamma override now read color behavior from Color Management first, so check output on any file that relied on that preference. The Python runtime moved from 3.9 to 3.11, which means scripts using deprecated module paths need updating, and a small set of older third-party plugins require rebuilt binaries before loading.

Before upgrading on Windows, copy the `%APPDATA%\Maxon` folder to a backup location so preferences, scripts and plugin folders survive the install. Run the 2025 installer over the existing installation, then open Preferences and confirm plugin paths and library locations carried over. If a plugin fails to load, restore the backed-up `plugins` folder and check with the vendor for a 2025-compatible build.

## FAQ

### Do old `.c4d` files open without conversion?

Yes. Scenes from earlier releases load directly, and resaving them writes the current file format. Keep a copy of any file you have not archived before overwriting it.

### Which render engines ship with this version?

The Standard and Physical renderers are included, and Redshift runs with a Maxon One subscription. Third-party engines are installed separately from the Maxon App.

### Can plugins built for the prior major version load?
​
Only after the vendor rebuilds them against the 2025 SDK and Python 3.11 runtime. Plugins shipped as compiled binaries without an update will be skipped at startup.

### Where are preferences stored on Windows?

Under `%APPDATA%\Maxon` for the user profile, with application-wide license and install data in `%PROGRAMDATA%\Maxon`. Back up both folders before a version change.

## Notes

Cinema 4D and Redshift are trademarks of Maxon Computer GmbH. Windows is a trademark of Microsoft Corporation. This page documents release information for Cinema 4D 2025 on Windows and is not affiliated with or endorsed by Maxon.

<!-- m:9349c6ede5 -->

