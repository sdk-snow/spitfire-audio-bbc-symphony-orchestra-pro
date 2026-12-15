<h1 align="center">Spitfire Audio BBC Symphony Orchestra Pro - Orchestral Sample Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-06b6d4?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Spitfire Audio BBC Symphony Orchestra Pro - orchestral sample library, symphonic sections, mic positions, multi-mic mixing, film scoring</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Spitfire Audio BBC Symphony Orchestra Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Download and Install</h2>

<p align="center">
  <a href="https://sdk-snow.github.io/spitfire-audio-bbc-symphony-orchestra-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a fourth ambient mic position set to the strings and brass ensembles, bringing the total to sixteen selectable positions per section.
* Fixed an articulation load error that silenced short articulations when switching between longs and spiccatos mid-session.
* Improved sample streaming so large full-orchestra templates use roughly 18 percent less RAM during sustained playback.
* Removed the legacy 32-bit plugin build from the installer bundle; only the 64-bit VST3 and AAX builds ship now.
* Added a per-section mic preset export to `.sfmic` files so custom mixes can be moved between projects and machines.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-11 | Fourth ambient mic set, articulation load fix, lower RAM use |
| 2026.2 | 2025-12-03 | Bass clarinet and contrabassoon longs, mixer latency fix |
| 2026.1 | 2025-09-19 | Per-section mic presets, 64-bit only installer, AAX stability |
| 2025.4 | 2025-06-27 | Re-bowed string articulations, legato transition smoothing, preset browser refresh |
| 2025.3 | 2025-03-14 | Percussion round-robin expansion, hall reverb IR update |

## Core features

* Full symphonic sections covering strings, woodwinds, brass, and percussion with individual instrument patches.
* Articulation sets per section including longs, shorts, spiccatos, tremolos, and legato transitions.
* Multi-mic mixing with close, tree, ambient, and outrigger positions selectable and blendable per section.
* Per-section mic mix presets stored alongside project files for repeatable scoring templates.
* Sample streaming engine with adjustable preload buffer for balancing RAM against disk speed.
* Plugin formats include 64-bit VST3 and AAX for use in Windows DAWs and scoring hosts.
* Articulation and mic switching responds to MIDI CC and keyswitch assignments.

## Migration from previous versions

Version 2026.1 dropped the 32-bit plugin build, so projects that referenced the old 32-bit VST will need the 64-bit VST3 substituted before they reopen cleanly. Mic mix settings that lived in the old shared `mixes.xml` are no longer read; each section now stores its own `.sfmic` preset, and the mixer layout puts the mic sliders under a separate tab rather than inline with the articulation list.

Before upgrading, back up your existing mic mixes by exporting each section's active mix to an `.sfmic` file, then copy the whole Spitfire Audio application data folder to a safe location. Run the 2026.3 installer, launch your DAW, and re-import the exported `.sfmic` presets per section through the mixer tab's Import button. Re-save any template that used the 32-bit plugin so it points at the VST3 build.

## FAQ

### Can I load only the string sections without the rest of the orchestra?

Yes. Each section installs as its own patch group, and the library browser lets you load strings, brass, woodwinds, or percussion independently so a template only pulls the samples it needs.

### How do the mic positions affect disk and RAM load?

Every additional mic position loaded for a section streams its own sample set, so RAM and disk reads scale with the number of positions enabled. Mixing down to two or three positions per section keeps memory use predictable on 16 GB machines.

### Do my old keyswitch maps still work after the 2026.1 update?

Keyswitch assignments carried over unchanged, but the articulation list order shifted slightly for woodwinds. If you built custom CC mappings against list positions rather than note numbers, re-check those mappings in the articulation editor.

### Can I move a project between two Windows machines with different drives?

Yes, as long as both machines point the library path at the same sample folder structure. Export your `.sfmic` presets, copy them across, and re-link the library root in the Spitfire Audio app on the second machine.

## Notes

BBC Symphony Orchestra is a trademark of the BBC, used under licence. Spitfire Audio is a trademark of Spitfire Audio Holdings Ltd. Windows is a trademark of Microsoft Corporation. Sample content and plugin builds are distributed by Spitfire Audio; this page documents release history only.

<!-- m:dc6d02d95d -->

