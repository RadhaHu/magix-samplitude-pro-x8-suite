<h1 align="center">Magix Samplitude Pro X8 Suite - Hybrid Audio Production DAW on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2b8a3e?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Magix Samplitude Pro X8 Suite - object-based editing, analog modeling, spatial audio mixing, multitrack recording</i></p>

<p align="center"><img src="./assets/cover.png" alt="Magix Samplitude Pro X8 Suite on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">💾 One-Click Setup</h2>

<p align="center">
  <a href="https://radhahu.github.io/magix-samplitude-pro-x8-suite/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added nested object grouping in the Object Editor so stacks of objects can be collapsed and moved as a single unit.
* Fixed a crash when rendering multichannel projects to MP3 at bitrates above 320 kbps on Windows 11 24H2.
* Improved VCA automation smoothing during playback, reducing audible stepping on dense fader moves.
* Removed the legacy DirectX plug-in wrapper and added VST3 as the default insert format for all new tracks.
* Updated the ASIO driver handling to reinitialize audio devices after sleep and wake cycles without a restart.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 22.3.1 | 2026-02-11 | Nested object grouping, MP3 render fix, VST3 default inserts |
| 22.3.0 | 2026-01-20 | Spatial audio bus routing, VCA smoothing, ASIO wake fix |
| 22.2.4 | 2025-11-06 | Stem export presets, object channel EQ fixes, Windows 11 24H2 support |
| 22.2.0 | 2025-09-16 | Analog modeling updates, tape saturation modes, mix undo history |
| 22.1.2 | 2025-06-30 | Multitrack recording stability, AAF import corrections, UI scaling |

## Core features

* Edit audio at the object level, with per-object fades, gain, pitch, and plug-ins.
* Mix multichannel sessions up to surround and immersive layouts with a spatial panning stage.
* Run analog modeling chains including tape saturation, tube stages, and compressor emulations.
* Record multitrack takes with loop recording, take comping, and automatic punch-in.
* Master with spectral editing, time-stretching, and loudness metering in the master section.
* Exchange sessions through AAF, OMF, and Broadcast Wave with embedded timecode.
* Automate any parameter with read, touch, and latch modes across tracks and buses.

## Migration from previous versions

Projects saved in Samplitude Pro X7 open in X8 with objects, automation, and plug-in chains intact, but any legacy DirectX inserts are bypassed because the wrapper is no longer shipped. Audio settings moved to a single device page per driver, and the old global record options now live under the track's recording settings. Temp file paths and project caches are migrated automatically on first launch.

Before upgrading, back up your X7 project folders and export a copy of the plug-in list from the Help menu in X7. Run the X8 installer, choose to import settings from the previous installation, then re-scan VST3 folders under File, Settings, Plug-ins. Confirm your audio device is selected on the new device page and open a recent project to verify routing.
​
## FAQ

### Does Samplitude Pro X8 Suite still open projects created with older DirectX plug-ins?

The projects open and the track structure is preserved, but DirectX inserts are inactive. Replace them with the equivalent VST3 versions and re-save before rendering.
​
### How do spatial audio objects behave when a session is reduced to stereo?

Each spatial object carries a stereo fold-down setting in its inspector. The fold-down is applied when the master output format is switched to stereo.

### Can I keep X7 and X8 installed on the same Windows machine?

Yes, both versions install side by side. Sessions are only shared if you convert them, so keep separate project folders for each version.

### Where did the global record options go?

They are now part of the track recording settings. Open the track inspector, select the Recording tab, and the punch-in and pre-roll options are there.

## Notes

Magix and Samplitude are trademarks of Magix Software GmbH. Windows is a trademark of Microsoft. Feature availability and file format support may differ between license editions, so check the build information in the Help menu of your installed version.

<!-- m:457099ef56 -->
