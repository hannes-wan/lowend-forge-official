# LowEnd Forge — Offline AI Bass Tab Generator & Local Bass Isolation Studio

<div align="center">

<h3>Drop in any local MP3, WAV, or FLAC song — isolate the bass offline and follow synchronized 4-string, Drop D, or 5-string bass tab for the entire track free.</h3>

![Community Edition — Full-Song Bass Tab Free](https://img.shields.io/badge/Community_Edition-Full--Song%20Tab%20Free-10b981?style=for-the-badge)
![Local HTDemucs + CREPE + Basic Pitch AI](https://img.shields.io/badge/AI-Local%20HTDemucs%20%2B%20CREPE-8b5cf6?style=for-the-badge)
![4-String + Drop D + 5-String Bass TAB](https://img.shields.io/badge/Tunings-4--String%20%2B%20Drop%20D%20%2B%205--String-2563eb?style=for-the-badge)
![Bass-Only / No-Bass Practice Mixer](https://img.shields.io/badge/Mixer-Bass--Only%20%2B%20No--Bass-d97706?style=for-the-badge)
![A4 PDF + MIDI + TXT + WAV Export](https://img.shields.io/badge/Export-PDF%20%2B%20MIDI%20%2B%20WAV%20%28Pro%29-0f766e?style=for-the-badge)
![Native Rust Engine — Zero Cloud Upload](https://img.shields.io/badge/Engine-Native%20Rust%20%E2%80%A2%20Offline-475569?style=for-the-badge)

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/lowend-forge/download/) [![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/lowend-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/lowend-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/lowend-forge/download/)

**[Download Community Edition](https://hannes-software.com/lowend-forge/download/)** · [Watch demo](https://hannes-software.com/watch/lowend-forge/) · **[Try Midnight Pocket Groove Audio & PDF](https://hannes-software.com/lowend-forge/#media-samples)** · **[Free Online Bass Tuner](https://hannes-software.com/tools/bass-tuner/)**

[Why LowEnd Forge](#why-lowend-forge) · [Compare](#how-lowend-forge-compares) · [AI Pipeline](#offline-bass-isolation--transcription-pipeline) · [Demo](#hear-and-read-a-real-conversion-midnight-pocket-groove) · [Play-Along](#4-string-drop-d--5-string-rehearsal-playbook) · [Edit & Export](#fingering-edits-articulations--export-formats) · [Editions](#community-edition-vs-optional-licensed-workflows) · [Downloads](#downloads) · [FAQ](#frequently-asked-questions)

![LowEnd Forge audio-to-bass-tab workbench showing separated bass waveform, chord changes, and synchronized fret numbers.](https://images.hannes-software.com/assets/lowend-forge/screenshots/workbench-overview-2077982aea.webp)

<sub><strong>LowEnd Forge v0.1.18</strong> on <strong>Midnight Pocket Groove</strong> (<code>E min · 112 BPM</code>) — separated waveform, <code>Em7 → Cmaj7 → Am7 → B7</code> chord strip, 4-string tab with pull-off/slap tags, and dedicated <strong>Bass / Backing / Synth</strong> mixer faders.</sub>

</div>

---

> [!TIP]
> **Hear and read a real conversion in 10 seconds:** Open **[Midnight Pocket Groove](https://hannes-software.com/lowend-forge/#media-samples)** (`112 BPM`, 8 bars in `E minor`) to toggle **Full mix → Bass only → Backing track** alongside the matching exported A4 PDF tab and 58-note MIDI — or install free Community Edition, click **Try Groove** on the start screen, and press <kbd>Space</kbd> to follow the frets live before dropping in your own MP3.

---

## Why LowEnd Forge?

Bassists looking for a **bass tab generator**, **bass tab maker**, or **song to bass tab converter** run into three recurring dead ends: cloud AI transcription sites that cut free previews off at 20–30 seconds and charge recurring subscriptions; notation editors like Guitar Pro that can attach an audio track but cannot transcribe a single note from an MP3; or generic stem splitters that isolate low end without turning those notes into readable fret positions, chord changes, or printable charts.

**LowEnd Forge** puts local bass isolation, automatic transcription, and play-along rehearsal into one dedicated offline desktop studio:

- **Full-song local bass isolation & tab free in Community Edition:** No 30-second preview wall and no cloud uploads. Open any local `MP3`, `WAV`, `FLAC`, `M4A`, `OGG`, `AIFF`, or `AIF` file and transcribe the **entire song** locally on Windows, macOS, or Linux.
- **Purpose-built for real bass necks (`4-string`, `Drop D`, `5-string`):** Choose standard 4-string (`E A D G`), Drop D (`D A D G`) for open low D / D♯ first-fret lines, or standard 5-string (`B E A D G`) with a dedicated low-B fifth tab line so low notes land on playable frets from the start.
- **Dedicated `bass-only` and `no-bass` rehearsal faders (v0.1.18):** Once separation finishes, flip seamlessly between **Full mix**, **Bass** (`bass-only`), **NoBass** (`no-bass` backing track), or backing + transcribed synth bass without losing your bar position — then save everything into a reusable `.lforge` project free.
- **Fast fretboard-first refinement & clean exports (Pro / Team):** Reassign strings without changing pitch (`S`), mark slides, hammer-ons, pull-offs, ghost notes, and slaps, selectively quantize only the bars you highlight (`Q`), and export printable **A4 PDF**, **MIDI** (for DAWs or Guitar Pro), **Plain Text Tab & Notes (`.txt`)**, or standalone **`bass-only` / `no-bass` WAV** stems (`Ctrl+E`).
- **100% local bundled AI pipeline:** Ships pinned **HTDemucs** bass specialist, **Basic Pitch** onset detection, **CREPE** full monophonic pitch tracking, and **ONNX Runtime** inside the desktop package so unreleased band demos never leave your disk.

---

## How LowEnd Forge Compares

Choosing between an AI **bass tab creator**, a web learning platform, a cloud stem app, and a manual score engraver depends on whether you are starting from a raw audio recording or an existing tab file. Here is how **LowEnd Forge** compares:

| Tool | Offline Desktop | Transcribes MP3 Audio to Bass Tab | Free Full-Song Review | Bass-Only & No-Bass Mixer | 4-/5-String & Drop D | Linux Native | Account Required |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **LowEnd Forge** | ✅ Native Rust | ✅ Local AI + Chord Sync | ✅ Full Song + `.lforge` | ✅ Dedicated Faders | ✅ 4 / Drop D / 5 | ✅ AppImage | ✅ None (Community) |
| **Klangio Bass2Notes** | ❌ Cloud Web/App | ✅ Cloud AI | ❌ Short Preview Cap | ⚠️ Separate Tool | ✅ Yes | ❌ Web Only | ❌ Account + Sub |
| **Moises.ai** | ❌ Cloud Upload | ❌ Chords / Stems Only | ⚠️ Monthly Caps | ✅ Cloud Stems | ❌ No Bass Tab | ❌ No | ❌ Account + Sub |
| **Soundslice** | ❌ Cloud Web | ❌ Manual / Video Sync | ⚠️ Web Player | ❌ No Stem Split | ✅ Manual Editor | ⚠️ Browser | ❌ Account |
| **Guitar Pro 8** | ✅ Desktop | ❌ Audio Sync Only (No AI) | ❌ Trial Only | ❌ No Stem Split | ✅ Manual Engraver | ❌ No | ⚠️ License |
| **AnthemScore** | ✅ Desktop | ⚠️ General Staff/Pitch | ❌ 30s Demo Cap | ❌ No Bass Isolation | ⚠️ Generic Tab | ✅ Yes | ⚠️ License |

**[Read our complete bass tab vs. sheet music & audio-to-tab guide →](https://hannes-software.com/lowend-forge/help/compare-audio-to-bass-tab-generators/)**

> [!NOTE]
> **Honest scope boundary:** LowEnd Forge is **strictly a bass-first transcription studio** for **4-string, Drop D, and 5-string bass** — it does **not** transcribe 6-string guitar chord strums or polyphonic guitar solos, and the desktop Export menu does **not** expose native Guitar Pro (`.gp`) or MusicXML export (import exported MIDI into Guitar Pro and keep the A4 PDF beside it for string/fret positions). Also, no automatic transcription engine is 100% flawless on dense sub-bass synth mixes, heavy fuzz distortion, or buried ghost notes — a clean built-in demo cannot substitute for verifying your own track by ear. Need 6-stem full-band separation? See **[Session Craft](https://hannes-software.com/session-craft/)**. Need drum sheet music? See **[Backbeat Forge](https://hannes-software.com/backbeat-forge/)**.

---

## Offline Bass Isolation & Transcription Pipeline

Every decode, neural bass-isolation pass, onset/pitch extraction, and playback mix runs completely locally on your computer:

```text
  Local Audio Recording
  MP3/WAV/FLAC/M4A/OGG
            │
            ▼
   HTDemucs Bass Split
    ┌───────┴───────┐
    ▼               ▼
bass-only        no-bass
(Isolated)      (Backing)
    │               │
    ▼               │
CREPE + Basic Pitch │
+ Chord Detection   │
    │               │
    ▼               ▼
4/5-String & Drop D Tab
+ Dedicated Bass/Backing
  Faders + A/B Loop
  + .lforge Save (Free)
            │
            ▼
Fingering Edits + Quant
  + A4 PDF / MIDI / TXT
  + Standalone WAV (Pro)
```

---

## Hear and Read a Real Conversion: `Midnight Pocket Groove`

Before loading your own tracks, test the complete audio-to-tab pipeline on **`Midnight Pocket Groove`** — an 8-bar `E minor` groove at **`112 BPM`** available both online at **[hannes-software.com/lowend-forge/#media-samples](https://hannes-software.com/lowend-forge/#media-samples)** and built directly into the desktop app via **Try Groove**:

1. **Audition full mix vs. isolated bass vs. backing track:** Press <kbd>Space</kbd> and switch smoothly between **Full mix**, **Bass** (`bass-only`), and **NoBass** (`no-bass` backing track). Notice how toggling to **Bass** reveals kick-drum thumps that vanish cleanly when only the bass line plays.
2. **Follow the first two bars on the tab & A4 PDF:** Over **`Em7`**, two open **E** notes (`0` on the lowest line) jump straight up to **fret `2` on the D string** (`E2`, starting at `536 ms` in the text log) before landing on **`Cmaj7`** at bar 2.
3. **Spot real playing techniques in the timeline:** Look inside bar 2 for a **pull-off (`P-Off`)** on the D string and inside bar 3 for a **slap (`Slap`)** on fret `2` of the G string — inspect both in the desktop editor and compare against the downloadable **A4 PDF** and **58-note MIDI**.

---

## 4-String, Drop D & 5-String Rehearsal Playbook

### Step-by-Step Song-to-Bass-Tab Workflow

1. **Open any full mix or isolated bass file:** Press <kbd>Ctrl</kbd>+<kbd>O</kbd> (<kbd>⌘</kbd>+<kbd>O</kbd> on macOS) or drag an `MP3`, `WAV`, `FLAC`, `M4A`, `OGG`, `AIFF`, or `AIF` file straight onto the window. Leave **bass separation** enabled for full-band songs; switch it off in analysis settings if you already have a dry solo bass track.
2. **Match your physical bass tuning before reading:** Pick the exact tuning shown above the tab so fret numbers land on real strings:

| Instrument Tuning | Lowest → Highest String | When to Choose It |
| --- | :---: | --- |
| **Standard 4-String** | `E  A  D  G` | Classic rock, pop, funk, soul, jazz, Motown (`0` on bottom line = low E) |
| **4-String Drop D** | `D  A  D  G` | Rock, metal, and modern riffs using open low `D` (`0`) and `D♯` (`1`) on the bottom line |
| **Standard 5-String** | `B  E  A  D  G` | Modern R&B, gospel, metal, and synth-bass covers needing the dedicated 5th low-`B` line |

3. **Isolate the bass or mute it to play along:** Version `0.1.18` exposes dedicated **Bass** and **Backing** faders once separated — solo **Bass** to dissect ghost notes and kick-bass lock, or mute it (**NoBass**) to play live with the rest of the band while following the scrolling frets and chords.
4. **Loop hard fills & save your `.lforge` session free:** Bracket tricky bars with `[` and `]`, toggle looping with `L`, and save a **`.lforge`** project (`Ctrl+S` / `⌘S`) bundling audio, separated tracks, and tab so you never re-run analysis next session.

![LowEnd Forge playback review workspace with Bass solo, NoBass backing faders, and loop markers.](https://images.hannes-software.com/assets/lowend-forge/screenshots/playback-review-446d3718c8.webp)

<sub><strong>Playback review workspace</strong> — dedicated <strong>Bass</strong> and <strong>Backing</strong> faders, A/B loop markers, synchronized chord changes, and real-time tab scrolling for zero-friction play-along rehearsal.</sub>

### Essential Keyboard Shortcuts Reference

| Shortcut (Win / Linux · macOS) | Action | Edition |
| --- | --- | :---: |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> · <kbd>⌘</kbd>+<kbd>O</kbd> | Open audio file (`MP3`, `WAV`, `FLAC`, `M4A`, `OGG`, `AIFF`, `AIF`) | Free Community |
| <kbd>Space</kbd> | Play / Pause synchronized audio & tab | Free Community |
| <kbd>[</kbd> / <kbd>]</kbd> / <kbd>L</kbd> | Set Loop Start / Set Loop End / Toggle A-B Looping | Free Community |
| <kbd>F</kbd> | Fit entire song timeline back on screen | Free Community |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> · <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>O</kbd> | Save / Open `.lforge` project (preserves audio, stems & tab) | Free Community |
| <kbd>S</kbd> | **Switch string without changing pitch** (e.g., open `D` ↔ fret `5` A string) | Pro / Team |
| <kbd>0</kbd>–<kbd>9</kbd> / <kbd>←</kbd> <kbd>→</kbd> | Enter fret number / move note by 1 grid step (<kbd>Shift</kbd>+arrow = `10 ms` nudge) | Pro / Team |
| <kbd>Q</kbd> | Quantize selected notes (or whole track if nothing selected) | Pro / Team |
| <kbd>Ctrl</kbd>+<kbd>D</kbd> · <kbd>A</kbd> · <kbd>Del</kbd> | Duplicate selected chorus / Toggle note audition / Delete selection | Pro / Team |
| <kbd>Ctrl</kbd>+<kbd>E</kbd> · <kbd>⌘</kbd>+<kbd>E</kbd> | Open **Export** dialog (PDF, MIDI, TXT, standalone Bass / No-Bass WAV) | Pro / Team |

[Read the song-to-bass-tab quickstart guide →](https://hannes-software.com/lowend-forge/help/quickstart/)

---

## Fingering Edits, Articulations & Export Formats

Every note on a bass neck exists in multiple playable positions (for example, `A` on the open A string versus fret `5` on the E string, or `D` on the open D string versus fret `5` on the A string). With **Professional** or **Team**, refine automatic transcriptions — or start from a blank session and double-click strings to write original bass lines from scratch:

![LowEnd Forge editable 4-string and 5-string bass tablature view for adjusting frets, strings, and quantization.](https://images.hannes-software.com/assets/lowend-forge/screenshots/bass-tab-detail-11158c4ab3.webp)

<sub><strong>Fretboard & tab editor (Pro / Team)</strong> — click any note to switch strings preserving pitch (<code>S</code>), assign technique markings, fine-tune start timing in <code>10 ms</code> increments, or quantize selected bars.</sub>

- **Re-finger without changing pitch (`S`):** Select a note in the timeline and press <kbd>S</kbd> to cycle alternate playable strings for that exact pitch in your current tuning. *(Tip: if every fret on the bottom string looks two frets off, switch tuning between Standard 4-string and Drop D before moving notes manually!)*
- **Mark real bass articulations:** Right-click any note to tag **`H-On`** (hammer-on), **`P-Off`** (pull-off), **`Slide`**, **`Ghost`**, **`Slap`**, or **`Norm`** to clear a marking.
- **Tighten timing safely (`Q`):** Pick an `1/8`, `1/16`, or `1/32` grid in the toolbar, highlight **only** the bars you want tightened (so fast pickup grace notes don’t snap away onto beat 1), and press <kbd>Q</kbd>. Use **Save Project As** beforehand to keep an unquantized backup.

### Complete Export Format Matrix (`Ctrl+E` / `⌘E`)

| Goal | Output Format | Edition & Mode | Practical Notes |
| --- | --- | :---: | --- |
| Reopen stems, mixer & tab on any machine | **`.lforge` project** | **Free Community** | Stores audio, separated tracks & tab — zero re-analysis on reopen |
| Print a rehearsal chart for music stand / band | **A4 PDF (`.pdf`)** | **Pro / Team** | Displays tuning, tempo, time signature, chord symbols & exact fret positions |
| Put the bass line into a DAW or **Guitar Pro 8** | **MIDI (`.mid`)** | **Pro / Team** | Carries pitch, timing & velocity (match project BPM on import; keep PDF beside it for Guitar Pro fingerings since MIDI omits string/fret) |
| Play along without the original bassist | **No-Bass Backing Track (`-no-bass.wav`)** | **Pro / Team (Standalone)** | Exports clean `no-bass` rehearsal audio after local bass separation |
| Study or sample the isolated bass tone | **Isolated Bass Stem (`-bass.wav`)** | **Pro / Team (Standalone)** | Exports `bass-only` stereo WAV after local bass separation |
| Audit exact note timings in a spreadsheet / log | **Plain Text Tab & Notes (`.txt`)** | **Pro / Team** | Tab-separated log with pitch, start time (`ms`), duration, velocity, string, fret & technique |

[Read the tab editing & fingering guide →](https://hannes-software.com/lowend-forge/help/editing-tab/) · [Read the PDF, MIDI & WAV export guide →](https://hannes-software.com/lowend-forge/help/export-formats/)

---

## Community Edition vs. Optional Licensed Workflows

**LowEnd Forge Community Edition is free to download and use** across full-length songs with no 30-second cap and no account required. Optional licensing (`Professional` 1 seat / `Team` 3 seats) unlocks editing, quantization, and file export when you are ready to refine and share charts or audio stems.

| Capability | Free Community Edition | Optional Licensed (Professional / Team) |
| --- | :---: | :---: |
| Local `MP3`, `WAV`, `FLAC`, `M4A`, `OGG`, `AIFF`, `AIF` import | ✅ Included | ✅ Included |
| **Full-song local bass isolation** (HTDemucs, no 30s limit) | ✅ Included | ✅ Included |
| Automatic **4-string (`E A D G`), Drop D (`D A D G`), & 5-string (`B E A D G`)** bass tab + chord detection | ✅ Included | ✅ Included |
| Dedicated **Bass (`bass-only`) & Backing (`no-bass`)** mixer + A/B phrase looping | ✅ Included | ✅ Included |
| Save & reopen **`.lforge`** projects | ✅ Included | ✅ Included |
| Note pitch/fret/string editing (`S`), articulations (`H-On`/`P-Off`/`Slide`/`Ghost`/`Slap`), blank tab creation & quantization (`Q`) | — | ✅ Unlocked |
| Export **A4 PDF tab**, **MIDI (`.mid`)**, **Plain Text Tab (`.txt`)**, and standalone **`bass-only` / `no-bass` WAV** (`Ctrl+E`) | — | ✅ Unlocked |

> [!NOTE]
> **Local AI transcription vs. license checks:** All audio decoding, HTDemucs bass isolation, CREPE/Basic Pitch transcription, playback, and `.lforge` project storage run **100% locally on your workstation** with zero cloud uploads. Community Edition needs no account or internet connection. Optional Website Direct license keys require an internet connection for initial activation and periodic verification. [Compare desktop editions on hannes-software.com →](https://hannes-software.com/lowend-forge/license/)

---

<div id="downloads"></div>

## Download LowEnd Forge 0.1.19

LowEnd Forge Community Edition is free to download and use.

- **Linux x64 (AppImage)** [lowend-forge-0.1.19-linux-x64.AppImage](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.19/lowend-forge-0.1.19-linux-x64.AppImage) · 268.0 MiB
- **macOS universal** [lowend-forge-0.1.19-macos-universal.dmg](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.19/lowend-forge-0.1.19-macos-universal.dmg) · 263.4 MiB
- **Windows x64** [lowend-forge-0.1.19-windows-x64-setup.exe](https://github.com/hannes-wan/lowend-forge-official/releases/download/v0.1.19/lowend-forge-0.1.19-windows-x64-setup.exe) · 273.9 MiB

[SHA-256 checksums](SHA256SUMS) · [Installation help](https://hannes-software.com/lowend-forge/download/)

<details>
<summary><strong>Platform Installation Notes & SHA-256 Checksum Verification (Click to Expand)</strong></summary>

<br>

Every official release includes a verified [`SHA256SUMS`](SHA256SUMS) manifest so you can check installer integrity before launching:

- **Windows (`x64` `.exe`):** Guided NSIS installer (`Windows 10` / `Windows 11`) bundling HTDemucs, Basic Pitch, CREPE, and ONNX Runtime locally. Also published separately on the Microsoft Store. Verify via PowerShell:
  `Get-FileHash .\lowend-forge-*-windows-x64-setup.exe -Algorithm SHA256`
- **macOS (`Universal` `.dmg` — Apple Silicon & Intel):** Developer ID signed and notarized DMG. Drag **LowEnd Forge** to **Applications** and verify via Terminal:
  `shasum -a 256 -c SHA256SUMS --ignore-missing`
- **Linux (`x64` `.AppImage`):** Portable self-contained bundle for mainstream `x64` distributions (`glibc 2.35+`, PipeWire / PulseAudio / ALSA). Verify and launch via Terminal:
  `sha256sum -c SHA256SUMS --ignore-missing && chmod +x lowend-forge-*.AppImage && ./lowend-forge-*.AppImage`

</details>

---

## Troubleshooting, Architecture & Privacy

<details>
<summary><strong>Troubleshooting Matrix — Tuning Offsets, WAV Export, Sub-Bass Bleed & Linux Launch (Click to Expand)</strong></summary>

<br>

| Symptom | What to Check First | Exact Fix |
| --- | --- | --- |
| **Every note on the bottom string looks 2 frets off** | Active tuning selector (`Standard` vs `Drop D`) | Switch tuning above the tab between **Standard 4-string (`E A D G`)** and **Drop D (`D A D G`)** before editing individual frets. |
| **WAV export options are dimmed or missing** | Standalone app & bass separation toggle | Launch the **standalone** LowEnd Forge app, confirm **bass separation** is enabled in analysis settings, and run **AI Transcribe** so both isolated bass and no-bass stems exist. |
| **Guitar Pro places MIDI notes on awkward frets** | Standard MIDI has no string/fret metadata | Keep the exported **A4 PDF** beside Guitar Pro 8 when importing `.mid` so you can restore exact string positions quickly. |
| **Fast pickup notes disappear after pressing `Q`** | Quantization grid coarseness & selection | Undo (`Ctrl+Z` / `⌘Z`), select **only** the notes you want aligned, switch to a finer grid (`1/16` or `1/32`), and press `Q` again. |
| **Dense distorted mix shows extra octave or ghost notes** | Sub-bass synth overlap or kick bleed | Solo **Bass** (`bass-only`) while looping (`[` / `]` / `L`) to check pitch against the waveform, then clean up unwanted transients or shift octaves in Pro. |
| **Linux AppImage won’t open on double-click** | Execute permission or missing `libfuse2` | Run `chmod +x lowend-forge-*.AppImage && ./lowend-forge-*.AppImage`, or launch with `--appimage-extract-and-run`. |

</details>

<details>
<summary><strong>Under the Hood — Bundled HTDemucs, Basic Pitch, CREPE & Privacy Architecture (Click to Expand)</strong></summary>

<br>

- **Native Rust + `egui` desktop studio:** Runs natively on Windows, macOS, and Linux with zero Electron, zero browser tab limits, and zero cloud queues.
- **Self-contained local AI stack:** Direct installers bundle pinned **HTDemucs** bass-specialist separation, **Basic Pitch** onset detection, **CREPE** full monophonic pitch tracking, and matching **ONNX Runtime** binaries locally.
- **Versioned `.lforge` project format:** Stores analysis state, mixer balance, loop settings, and any licensed tab edits in one local file so you can resume work across machines without re-running separation.
- **100% local audio privacy:** Your MP3/WAV songs, separated bass stems, and `.lforge` sessions never leave your disk. Complete component notices ship inside every installer and in [LICENSE.md](LICENSE.md).

</details>

---

## Frequently Asked Questions

<details open>
<summary><strong>1. How can AI help create accurate bass tabs from an audio recording?</strong></summary>

<br>

A dedicated **AI bass tab generator** solves the hardest step of learning by ear: separating the bass from kick drums and guitars locally (**HTDemucs**), detecting note onsets and pitches (**Basic Pitch + CREPE**), mapping notes onto playable 4-string, Drop D, or 5-string frets, and locking the tab directly to the audio waveform and chord changes. Because dense commercial mixes can still hide ghost notes or sub-bass synths, LowEnd Forge lets you solo the isolated bass, loop hard bars, and refine fingerings quickly instead of transcribing from scratch.

</details>

<details open>
<summary><strong>2. What are the best AI tools for transcribing bass from audio offline, and does LowEnd Forge transcribe 6-string guitar?</strong></summary>

<br>

Cloud services like Klangio Bass2Notes require uploading audio and limit free previews, while desktop engravers like Guitar Pro 8 do not transcribe audio at all. **LowEnd Forge** runs 100% offline on Windows, macOS, and Linux and lets you isolate and review the **entire song** free in Community Edition. Note that LowEnd Forge is **strictly built for 4-string, Drop D, and 5-string bass** — it does not generate 6-string guitar chord tabs. For piano audio transcription, see **[Keys Forge](https://hannes-software.com/keys-forge/)**; for drum notation, see **[Backbeat Forge](https://hannes-software.com/backbeat-forge/)**.

</details>

<details open>
<summary><strong>3. How much of a song can I convert from MP3 to bass tab for free?</strong></summary>

<br>

**The entire song.** **LowEnd Forge Community Edition is free to download and use** with no 30-second cap and no account — including local bass isolation, chord detection, 4-string / Drop D / 5-string tab viewing, dedicated Bass & Backing mixer playback, A/B looping, and `.lforge` project saving.

</details>

<details>
<summary><strong>4. How do I remove bass from a song and play along (or save a no-bass WAV)?</strong></summary>

<br>

Import your local song (`MP3`, `WAV`, `FLAC`, `M4A`, `OGG`, `AIFF`), let local bass separation finish, and choose **`NoBass`** in the mixer to mute the original bass while keeping drums, vocals, and guitars playing — free in Community Edition. To save a standalone **`no-bass`** backing track (`-no-bass.wav`) or **`bass-only`** isolated stem (`-bass.wav`), press `Ctrl+E` (`⌘E` on macOS) inside the standalone **Professional** or **Team** app.

</details>

<details>
<summary><strong>5. Does LowEnd Forge support 5-string bass and Drop D tuning?</strong></summary>

<br>

Yes. Choose **Standard 4-string (`E A D G`)**, **Drop D (`D A D G`)** (mapping open low `D` and `D♯` first fret cleanly on the bottom string), or **Standard 5-string (`B E A D G`)**, which adds the fifth line for low-`B` bass parts.

</details>

<details>
<summary><strong>6. Can Guitar Pro 8 convert an audio file into bass tab automatically?</strong></summary>

<br>

No — adding an audio track in Guitar Pro 8 plays synced audio behind an existing score without transcribing notes. Generate your bass tab from audio locally in **LowEnd Forge**, export **MIDI** (and **A4 PDF** for string/fret reference) in Pro or Team, and import the MIDI into Guitar Pro 8 to continue arranging.

</details>

<details>
<summary><strong>7. How is LowEnd Forge different from Soundslice?</strong></summary>

<br>

Soundslice is a cloud web platform built around syncing videos and manually authored interactive notation in a browser. LowEnd Forge is an offline native desktop **bass tab maker** that isolates bass locally from MP3/WAV recordings, generates editable 4-/5-string bass tab automatically, and saves local `.lforge` projects and printable PDFs with zero cloud uploads.

</details>

<details>
<summary><strong>8. Can I import an already-isolated bass stem without running separation?</strong></summary>

<br>

Yes. Open analysis settings and turn bass separation off before opening a solo bass track so LowEnd Forge transcribes the clean recording directly.

</details>

<details>
<summary><strong>9. Can I save my bass tab and come back to it later for free?</strong></summary>

<br>

Yes. **File → Save Project** (`Ctrl+S` / `⌘S`) saves your audio, separated bass/backing stems, loop points, and tab inside a `.lforge` file in free Community Edition — reopening it via **Open Project** (`Ctrl+Shift+O`) resumes instantly without running AI analysis again.

</details>

<details>
<summary><strong>10. Does LowEnd Forge export MusicXML or native Guitar Pro (`.gp`) files?</strong></summary>

<br>

No — the desktop Export menu exports **A4 PDF (`.pdf`)**, **MIDI (`.mid`)**, **Plain Text Tab & Notes (`.txt`)**, and standalone **`bass-only` / `no-bass` WAV** stems. For Guitar Pro or DAW workflows, export MIDI alongside the PDF chart.

</details>

<details>
<summary><strong>11. Does LowEnd Forge upload my audio files to the cloud?</strong></summary>

<br>

No. Audio decoding, local HTDemucs bass isolation, CREPE/Basic Pitch transcription, playback, and `.lforge` saves run completely offline on your computer.

</details>

<details>
<summary><strong>12. Are there free browser tools for bass tuning and bassline practice?</strong></summary>

<br>

Yes — try our zero-login browser tools right alongside LowEnd Forge: **[Online Bass Tuner](https://hannes-software.com/tools/bass-tuner/)**, **[Bassline Generator](https://hannes-software.com/tools/bassline-generator/)**, **[BPM & Key Finder](https://hannes-software.com/tools/bpm-key-finder/)**, and **[Online Metronome](https://hannes-software.com/tools/online-metronome/)**.

</details>

---

## Explore More Offline Music Apps & Free Web Tools

Every app in the Hannes Software suite runs **100% locally** on Windows, macOS, and Linux with zero subscription lock-in:

| Tool | What It Does | Link |
| --- | --- | --- |
| **Thump Forge** | Dedicated offline bass amp sim, bi-amp drive & cabinet IR rack (Standalone/VST3/AU) | [hannes-software.com/thump-forge/](https://hannes-software.com/thump-forge/) |
| **Bass Weave** | Chord-driven bassline accompaniment generator & DAW companion | [hannes-software.com/bass-weave/](https://hannes-software.com/bass-weave/) |
| **Session Craft** | Local 6-stem audio splitter, loop mixer & `SessionCraft.vst3` plugin | [hannes-software.com/session-craft/](https://hannes-software.com/session-craft/) |
| **Backbeat Forge** | Offline audio-to-drum sheet music & General MIDI transcription | [hannes-software.com/backbeat-forge/](https://hannes-software.com/backbeat-forge/) |
| **Keys Forge** | Offline AI piano audio-to-sheet-music & MIDI transcription | [hannes-software.com/keys-forge/](https://hannes-software.com/keys-forge/) |
| **Free Browser Bass Tools** | [Bass Tuner](https://hannes-software.com/tools/bass-tuner/) · [Bassline Generator](https://hannes-software.com/tools/bassline-generator/) · [BPM & Key Finder](https://hannes-software.com/tools/bpm-key-finder/) · [Online Metronome](https://hannes-software.com/tools/online-metronome/) | [All Web Tools](https://hannes-software.com/tools/) |

---

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE. New releases ship as AppImage.
- **macOS:** a current 64-bit macOS release.

## Community, Support & Legal

[LowEnd Forge help](https://hannes-software.com/lowend-forge/help/) · [Report a bug](https://github.com/hannes-wan/lowend-forge-official/issues/new?template=bug_report.yml) · [Private support](mailto:support@hannes-software.com) · [Security reports](SECURITY.md)

Hannes Software publishes LowEnd Forge installers here. The [software license](LICENSE.md) covers use and redistribution.
