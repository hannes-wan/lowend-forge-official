# LowEnd Forge

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/lowend-forge/download/)
[![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/lowend-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/lowend-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/lowend-forge/download/) [![Local first](https://img.shields.io/badge/Workflow-Local--first-7c3aed?style=flat-square)](https://hannes-software.com/lowend-forge/)

> Combine separated low-end audio, learned onset evidence, monophonic pitch tracking, and editable four-string tab.

Free Community Edition bass tab generator and bass transcription software for local audio-to-tab evidence, four-string review, and correction.

LowEnd Forge is a bass-first transcription workbench: isolate the low-end signal, draft four-string tab, follow the part against the waveform, correct the musical decisions, and export a chart that can leave the room.

**LowEnd Forge Community Edition is free to download and use.** Bass detection preview and tab viewing for evaluation. Editing, quantization, and export are optional licensed workflows.

[Download Community Edition](https://hannes-software.com/lowend-forge/download/) · [Product guide](https://hannes-software.com/lowend-forge/) · [Help](https://hannes-software.com/lowend-forge/help/) · [Report a bug](https://github.com/hannes-wan/lowend-forge-official/issues/new?template=bug_report.yml)

<!-- HANNES_STUDIO_HERO_START -->
### Hear & See It Live — Zero Subscription, 100% Offline

**Isolate bass offline, review waveform-synced editable 4-string bass TAB with scale/chord context, and export MIDI or PDF.**

[![Watch Interactive Audio A/B Demo](https://img.shields.io/badge/▶_Hear_Live_Audio_A%2FB-Watch_Walkthrough-2563eb?style=for-the-badge)](https://hannes-software.com/watch/lowend-forge/?utm_source=github&utm_medium=readme&utm_campaign=lowend-forge-hero) [![YouTube Short](https://img.shields.io/badge/YouTube-10s_Ear_Test-dc2626?style=for-the-badge&logo=youtube)](https://hannes-software.com/watch/lowend-forge/)

[![lowend-forge desktop workbench](https://hannes-software.com/assets/lowend-forge/screenshots/workbench-overview-08954ce0d4.webp)](https://hannes-software.com/watch/lowend-forge/?utm_source=github&utm_medium=readme&utm_campaign=lowend-forge-hero)
<!-- HANNES_STUDIO_HERO_END -->

## Download LowEnd Forge 0.1.12

| Platform | Package | Use it when |
| --- | --- | --- |
| Linux x64 (APPIMAGE) | [lowend-forge-0.1.12-linux-x64.AppImage](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.12/lowend-forge-0.1.12-linux-x64.AppImage) | Portable Linux desktop package |
| Linux x64 (DEB) | [lowend-forge-0.1.12-linux-x64.deb](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.12/lowend-forge-0.1.12-linux-x64.deb) | Debian, Ubuntu, Mint, and compatible systems |
| Linux x64 (RPM) | [lowend-forge-0.1.12-linux-x64.rpm](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.12/lowend-forge-0.1.12-linux-x64.rpm) | Fedora, RHEL, openSUSE, and compatible systems |
| macOS universal | [lowend-forge-0.1.12-macos-universal.dmg](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.12/lowend-forge-0.1.12-macos-universal.dmg) | macOS disk image |
| Windows x64 | [lowend-forge-0.1.12-windows-x64-setup.exe](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.12/lowend-forge-0.1.12-windows-x64-setup.exe) | Guided Windows installer |

Checksums, installation notes, and the complete platform matrix live on the [official download page](https://hannes-software.com/lowend-forge/download/).

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE (AppImage, DEB, and RPM packages).
- **macOS:** a current 64-bit macOS release.
- **Disk space:** a few hundred megabytes free for the application and its bundled resources.

## Why LowEnd Forge exists

Built for bass players, teachers, and transcribers who do not need another generic notation toy. LowEnd Forge is focused on the job that matters: turning a real recording into a playable, editable bass chart without losing the audio context.

> **Edition boundary:** The technical sections below describe the complete product surface and can include optional licensed workflows. The exact free Community Edition scope is listed separately below.

### Stop guessing under the guitars. Put the bass line on the grid.

LowEnd Forge is a local desktop command center for bass isolation, editable four-string tab, waveform-locked review, chord context, follow playback, quantization, and export. It does not pretend dense records are clean data. It gives bass players a faster way to get to the truth.

### Bass-first transcription

Run one focused pass that isolates the bass role, traces the low-register line, maps it to four-string positions, and keeps every note editable.

### Playable four-string tab

Review G-D-A-E string lanes with fret positions, waveform timing, chord regions, and automatic follow playback in one dense workbench.

### MIDI and PDF handoff

Use the current desktop export actions to write MIDI for pitch-and-timing work or PDF for a rendered bass-tab page. A separate MusicXML backend exists only as a limited compatibility draft and is not exposed by the current UI.

### The first pass is bass-first

- Start from a local song and run a bass-focused transcription path instead of feeding the whole mix to a generic note detector.
- Create an editable four-string tab draft with the waveform, chord regions, and playhead still in view, so every note can be checked against the recording.
- LowEnd Forge treats machine output as a disciplined first pass, not a fake miracle. The player still makes the final musical call.

### Correction is not an afterthought

- Wrong notes, timing, duration, string, fret, and position decisions can be fixed in the same workspace that plays the source audio.
- Quantize to practical grids when the draft needs to read cleanly, while keeping the listening workflow close enough to catch feel and placement.
- Undo, redo, dense string lanes, and note-level edit controls keep the bassist in charge instead of burying the work in a generic inspector.

### The chart leaves cleanly

- Use the visible MIDI action for playback or DAW work and PDF for a rendered lesson or rehearsal chart.
- The backend contains a MusicXML compatibility renderer for bass-clef notation. The current desktop UI does not expose it, and the file omits string and fret assignments.
- Community supports bass detection preview and tab viewing; optional licensed workflows add export, quantization, and advanced editing.

### A free Community Edition without a subscription leash

- Use it when a serious editable starting point saves more time than drawing every note from silence.
- No subscription is required for the Hannes desktop license model, and export is not trapped behind a recurring plan.
- The value is brutal and simple: analyze, follow, correct, quantize, and export without pretending software can replace a bassist's ear.

## Community Edition is genuinely useful

- Chord detection
- Bass detection
- Bass tab viewing

Optional licensed workflows are available for people who need the expanded feature set. Licensing details belong on the website; the Community Edition remains the free way to evaluate and use the core product.

## See the real desktop workflow

### Bass transcription workbench

![Bass transcription workbench — LowEnd Forge](https://hannes-software.com/assets/lowend-forge/screenshots/workbench-overview-585cd3c2e2.webp)

Audio waveform, detected notes, bass tab, chords, and export preview.

### Bass tab detail

![Bass tab detail — LowEnd Forge](https://hannes-software.com/assets/lowend-forge/screenshots/bass-tab-detail-9d1bdd6726.webp)

A close view of detected bass lines and fretboard positions.

### Playback review

![Playback review — LowEnd Forge](https://hannes-software.com/assets/lowend-forge/screenshots/playback-review-afc9912def.webp)

Follow the detected bass line against the audio timeline before exporting.

## Local-first by design

LowEnd Forge is a desktop workflow. Your working files stay on the machine unless you deliberately export or share them. The product page documents the exact capability boundary so the focused workflow can be evaluated on real evidence.

## Documentation

- [Editing and correcting bass tab](https://hannes-software.com/lowend-forge/help/editing-tab/)
- [LowEnd Forge export formats](https://hannes-software.com/lowend-forge/help/export-formats/)
- [LowEnd Forge quickstart](https://hannes-software.com/lowend-forge/help/quickstart/)

## Frequently asked questions

> **Community scope:** Community Edition is free and includes local audio import, full bass transcription, chord and tab review, playback, .lforge project save/open, and bass-only or no-bass WAV export; the optional permanent unlock adds advanced note editing, quantization, MIDI export, and PDF export.

<details>
<summary><strong>What's the difference between LowEnd Forge and Soundslice or Guitar Pro for bass transcription?</strong></summary>

Soundslice and Guitar Pro are powerful notation platforms built for multi-instrument playback. The Community Edition is free. Optional licensed capabilities add advanced workflows; see the product page for current access details. Workflow details: isolate the low-end signal, draft four-string tab, edit musical decisions against the waveform, and export. See the [full comparison](https://hannes-software.com/lowend-forge/blogs/lowend-forge-vs-soundslice-guitar-pro-musescore/).

</details>

<details>
<summary><strong>Does LowEnd Forge create perfect bass tabs automatically?</strong></summary>

No. It creates editable bass-tab drafts from local audio. The product speeds up transcription, it doesn't replace the bassist's ear.

</details>

<details>
<summary><strong>Are audio files uploaded for transcription?</strong></summary>

No. The workflow is designed for local desktop analysis — practice recordings, lessons, and song files stay on your machine.

</details>

<details>
<summary><strong>How much does LowEnd Forge cost?</strong></summary>

The Community Edition is free for bass-detection preview and tab review. Optional licensed export and editing workflows use the current in-product or store terms. There is no recurring subscription.

</details>

<details>
<summary><strong>Who uses LowEnd Forge?</strong></summary>

Bass players, teachers, and transcribers who want to turn songs into editable four-string bass tab — isolate the bass, follow the waveform, correct the musical decisions, and export a chart that can leave the room.

</details>

## Community, support, and security

- Bugs: [open a structured bug report](https://github.com/hannes-wan/lowend-forge-official/issues/new?template=bug_report.yml)
- Ideas: [request a focused workflow improvement](https://github.com/hannes-wan/lowend-forge-official/issues/new?template=feature_request.yml)
- Product help: [documentation and troubleshooting](https://hannes-software.com/lowend-forge/help/)
- Private support: [support@hannes-software.com](mailto:support@hannes-software.com)
- Security reports: follow [SECURITY.md](SECURITY.md); do not post sensitive files, credentials, patient data, or private captures in public issues.

## Official repository

This is the official public distribution and community repository for LowEnd Forge: verified release links, current screenshots, documentation routes, issue intake, and security guidance. Product development happens in a private workspace; public issues here are the right place to report reproducible product behavior and request focused improvements.
