<h1 align="center">Spitfire Audio Symphonic Brass - Orchestral Brass Sample Library on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-6366f1?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Spitfire Audio Symphonic Brass - orchestral brass library, film scoring samples, ensemble brass, solo articulations</i></p>

<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio Symphonic Brass on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ PowerShell Setup Button</h2>
​
<p align="center">
  <a href="https://dmitrygibson.github.io/spitfire-audio-symphonic-brass/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a dedicated Horn Ensemble Legato articulation with adjustable dynamic layer crossfade in the Articulation Settings panel.
* Fixed an issue where sustained trumpet notes could cut early when the sample cache was set below 2 GB.
* Improved disk streaming performance for the full brass ensemble patches, reducing initial load time by roughly 30 percent.
* Removed the legacy 16-bit patch set from the library browser; all patches now load from the 24-bit recordings only.
* Updated the Spitfire Audio App integration so library updates now verify file integrity before extracting.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Horn ensemble legato, cache fix, faster disk streaming |
| 2026.1 | 2026-01-15 | Trombone dynamic layers, browser filter, installer fix |
| 2025.11 | 2025-11-03 | Solo trumpet articulations, memory usage reduction |
| 2025.9 | 2025-09-22 | Tuba short notes re-recording, patch rename cleanup |
| 2025.7 | 2025-07-08 | New articulation panel layout, load time patch |

## Core features

* Ensemble sections for horns, trumpets, trombones and tuba, recorded in a large scoring stage.
* Solo articulations for each brass section including legato, staccato, marcato and sustained notes.
* Multiple dynamic layers per articulation, controlled through MIDI velocity or the mod wheel.
* Native integration with the Spitfire Audio App for library downloads and version management.
* Round-robin sample variations for repeated notes to reduce machine-gun repetition.
* Adjustable microphone positions, including close, tree and ambient mixes.
* Patch browser with search, tag filtering and per-project favourites.
* 24-bit recordings with support for 48 kHz and 96 kHz project sample rates.

## Migration from previous versions

Version 2026.2 drops the 16-bit patch set that shipped alongside earlier releases, so projects referencing 16-bit patch paths will prompt a missing-file dialog until those tracks are reassigned to the 24-bit equivalents. The library settings file also moved from the Documents folder to the AppData Roaming directory used by the Spitfire Audio App.

Before updating, back up your existing Spitfire Audio settings folder and any project templates that reference 16-bit patches. After running the update through the Spitfire Audio App, open each affected project, use the Replace Patch function to reassign tracks to the 24-bit patches, and confirm the new settings directory has been populated before deleting the old backup.

## FAQ
​
### Do the ensemble patches require a specific MIDI controller layout?

No. The patches respond to standard MIDI CC1 for dynamics and velocity for articulation switching, so any controller with a mod wheel works without remapping.

### Can I load only part of the library to save disk space?

Yes. The Spitfire Audio App lets you select individual sections and articulations during download, so you can install only the brass sections you use.

### Why do some articulations sound quieter after updating?

The dynamic layer gain values were recalculated in 2026.2 to match the 24-bit recordings. Rebalance the articulation volume in your template or use the gain trim in the Articulation Settings panel.

### Does the library work inside a DAW running as a VST3 host?

Yes. The library loads as a VST3 instrument, and the plugin exposes all articulations and microphone mixes to the host automation system.
​
## Notes

Spitfire Audio Symphonic Brass is a product of Spitfire Audio Holdings Ltd. Spitfire Audio, Symphonic Brass and related marks are trademarks of their respective owner. Windows is a trademark of Microsoft Corporation. All other product names are acknowledged as the property of their respective owners.

<!-- m:075d2413ae -->

