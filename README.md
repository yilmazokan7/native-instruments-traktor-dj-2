<h1 align="center">Native Instruments Traktor DJ 2 - Free Beat-Synced DJ Mixer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0969da?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Native Instruments Traktor DJ 2 - DJ mixing software, beat sync, track decks, built-in effects</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Traktor DJ 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Click to Install</h2>

<p align="center">
  <a href="https://yilmazokan7.github.io/native-instruments-traktor-dj-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added FLAC and AIFF import to the collection browser, including embedded artwork extraction.
* Fixed an audio dropout that occurred when switching between ASIO and WASAPI drivers while a deck was playing.
* Improved waveform rendering performance for long tracks over ten minutes, cutting first-load time roughly in half.
* Removed the legacy iTunes XML library importer from the Preferences menu.
* Updated the bundled controller mappings to include the latest firmware revision for the Traktor Kontrol S2 MK3.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2.9.1 | 2026-02-18 | FLAC and AIFF import, waveform performance fix, S2 MK3 mapping update |
| 2.9.0 | 2026-01-27 | New effects slot layout, cue point export, WASAPI stability fixes |
| 2.8.4 | 2025-11-12 | Hotcue sync fix, browser search speed, Windows 11 24H2 compatibility |
| 2.8.3 | 2025-09-30 | Sample deck volume fix, MIDI clock drift correction, UI scaling |
| 2.8.2 | 2025-08-05 | Playlist drag and drop fix, ASIO buffer warnings, crash on exit |
​
## Core features

* Mix two decks with automatic beat sync and manual tempo adjustment.
* Control track playback with cue points, loops, and instant doubles.
* Apply built-in effects such as delay, reverb, and filter to either deck.
* Browse and search local music collections by artist, title, BPM, and key.
* Save and recall cue points and loop regions per track.
* Connect MIDI controllers and supported Traktor Kontrol hardware.
* Record mixes to a local WAV file and export cue data for later sets.
* Adjust audio routing across ASIO, WASAPI, and direct sound drivers.

## Migration from previous versions

Version 2.9 changes how collections are indexed. The library database moves from the older `Traktor DJ 2\collection.nml` location to `Documents\Native Instruments\Traktor DJ 2\`, and the legacy iTunes XML importer has been removed. Cue points and loop regions stored with tracks are preserved, but playlists created in 2.8 or earlier should be exported before upgrading so they can be re-imported manually if needed.
​
To upgrade on Windows, close Traktor DJ 2 and copy the entire `Traktor DJ 2` folder from your user profile to a backup location. Run the 2.9.1 installer, let it complete the library re-index on first launch, then import any saved playlists through the browser's right-click import menu.

## FAQ

### Does Traktor DJ 2 run on Windows 10 as well as Windows 11?
Yes. Version 2.9.1 supports Windows 10 22H2 and Windows 11 23H2 or later, including the 24H2 update. Both 64-bit editions are supported, and a 32-bit build is not offered.
​
### Can I use Traktor DJ 2 without a native Instruments controller?
Yes. Keyboard and mouse control covers deck transport, sync, cue points, and effects. MIDI controllers from other manufacturers can be mapped, and the app also detects several Traktor Kontrol devices automatically.

### Where does Traktor DJ 2 store cue points and playlists?
As of version 2.9, cue points, loops, and playlists are stored in the library database under `Documents\Native Instruments\Traktor DJ 2\`. Older versions kept a `collection.nml` file inside the application data folder, which is no longer read.

### Does Traktor DJ 2 support timecode control with vinyl or CDJ setups?
No. Timecode control is a feature of Traktor Pro. Traktor DJ 2 focuses on beat-synced mixing with controllers, keyboard input, or the touch interface, and does not decode timecode signals.

## Notes
​
Traktor DJ 2 and Native Instruments are trademarks of Native Instruments GmbH. Windows is a trademark of Microsoft Corporation. This page is an independent release-notes resource and is not affiliated with or endorsed by Native Instruments. Feature availability may differ between Windows and iPad builds.

<!-- m:04f95777fd -->
