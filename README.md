<p align="center">
  <img src="screenshots/player.jpg" alt="SHIKARDOS AUDIO — now playing Audiophile Analog Collection Vol. 1 in DSD" width="300">
</p>

<h1 align="center">SHIKARDOS AUDIO</h1>

<p align="center"><b>A free hi‑fi music player for Android.<br>Your phone + a small USB DAC + wired headphones = a sound system that normally costs a fortune — in your pocket.</b></p>

<p align="center">
  <a href="https://github.com/SHIKARDOS/shikardos-audio/releases/latest"><b>⬇ Download the latest APK</b></a> ·
  <a href="https://shikardos.net">shikardos.net</a>
</p>

**Current release: SHIKARDOS AUDIO 1.2.9+1005 (8 December 2026).**

This update installs **over the already installed app** and keeps the library, playlists, settings and chats. The internal build number was raised so Android accepts updating from 1.2.8 and earlier 1.2.9 without reinstalling. Also fixed in this build: the Android widget playback button, Windows “Save as…”, localizations, and the SHALASH image cache.

| Build | APK | Size | SHA-256 |
|---|---|---|---|
| ARM64 (Android 8.0+) | [`SHIKARDOS-AUDIO-1.2.9+1005-arm64.apk`](https://shikardos.net/downloads/SHIKARDOS-AUDIO-1.2.9+1005-arm64.apk) | 82 751 602 bytes | `209DD355F200E65B3B0AC0AD3D1A12032113F42076C8E5CABE077560849C46F6` |
| ARMv7 (32‑bit) | [`SHIKARDOS-AUDIO-1.2.9+1005-arm.apk`](https://shikardos.net/downloads/SHIKARDOS-AUDIO-1.2.9+1005-arm.apk) | 73 003 644 bytes | `9757EE8EF8B1FD9F388B1CFCB957E6C77F0029E67544F0020C29D582FAAE5446` |

No ads. No accounts. No subscriptions. No tracking — your music and your habits stay on your phone.
Android 8.0 and newer · 18 interface languages, English included.

<p align="center">🔐 <b>SHALASH</b> — an end-to-end encrypted messenger inside the player, built on the open <b>KOVCHEG</b> protection technology: no phone number, no e-mail, <a href="https://github.com/SHIKARDOS/kon">open protocol and source</a>.</p>

---

## Why people install it

### 🎧 Bit‑perfect output to a USB DAC — without root
Android normally resamples everything on its way to a DAC. SHIKARDOS AUDIO ships its own USB audio driver (**VULAN**): the music goes straight into your DAC, bit for bit, at the file's own sample rate — 16/24/32‑bit PCM and native DSD / DoP. Volume is turned inside the DAC itself, so the music is never recalculated. The screen shows the whole **Signal path** — tap the format line under the song title to see exactly what happens to the sound from file to headphones.

In release 1.2.9+27 the VULAN pipeline received targeted fixes: control-pipeline clicks, the DoP→PCM transition artefact and a crossfade wheeze are gone. WavPack (`.wv`) with an **embedded CUE sheet** is now supported.

### 📻 Lossless radio you didn't know existed
Most internet radio is compressed MP3. A small number of stations around the world broadcast in **FLAC** — CD quality, some even higher. They are hard to find, and almost no player collects them. We did: a hand‑verified catalogue of FLAC stations, each one listened to and checked by ear that it really is lossless inside. Plus 1300+ more verified stations and 550 "single‑artist" stations that play one musician around the clock.

### 📡 Radar: stations ranked by *your* network
The same station plays differently for different people — it depends on your carrier, Wi‑Fi and where the server stands. **RADAR** turns your phone into a measuring instrument: it knocks on every station from your own network, times the first sound, and (with **Deep check**) listens for dropouts. The list then re‑orders itself so the stations that start fastest and play steadiest *for you* are on top.

### 🎚️ Sound tools
- Three equalizers: parametric **PEq** (a curve you drag with your finger), graphic **GEq** with 10 / 15 / 31 bands, and the spatial **ORBITAL** equalizer
- **21 300 headphone presets** — ready‑made curves for specific headphone models, plus your own
- **CRYSTAL** (clarity and air) and **GRAVITY** (deep bass without masking vocals)
- **AudioDNA** — a short hearing test; the player gently adapts the sound to your ears
- Loudness alignment across your whole library, a look‑ahead limiter against clipping, reverb spaces
- All of it works through the USB DAC too — and when every effect is off, the player says plainly that the sound is untouched

### 📱 One player, five Editions
Choose the layout that fits the device: **Phone**, **Tablet**, **Car head‑unit**, **TV** and **Remote**. The same engine, the same features.

### 🎵 Your music, in any format
FLAC, WAV, AIFF, ALAC, APE, WavPack (`.wv`, including embedded CUE), TAK, DSD (DSF/DFF) and hi‑res PCM, CUE sheets that split one‑file albums into tracks, lyrics from tags and .lrc files. Browse by albums, artists, tracks or **folders**.

### ☁️ Play straight from a cloud link
Paste a public share link to a folder on Google Drive, Yandex Disk or Cloud Mail.ru — the folder opens as an album and plays without downloading anything. Hi‑res and DSD included.

### ✨ Small things that make it home
Swipe on the cover to change songs or volume · sleep timer · alarm that wakes you with your favourite radio station · volume schedule for morning and night · record a radio stream to a file · backup and transfer of settings · in‑app updates only with your consent · several looks to choose from.

---

## SHALASH — the messenger inside the player (KOVCHEG)

SHALASH is a private messenger that lives inside SHIKARDOS AUDIO. It is not a separate app and has **no phone number, no SIM card, no server-side account**: your identity is a cryptographic key on your own device.

**What is actually implemented in 1.2.9+27:**

- **End-to-end encryption** — `X25519` key agreement → `HKDF-SHA256` key derivation → `AES-256-GCM` authenticated encryption.
- **Forward secrecy** — a symmetric ratchet (a new key for every message) plus a one-time ephemeral key per session. This is *not* the full Double Ratchet (the per-reply DH step is still a roadmap item).
- **Opt-in post-quantum exchange** — a hybrid `X25519 + ML-KEM-768` session, enabled only when both peers agree.
- **Streaming file container KF2** — native, 512 KB chunks, per-chunk nonce and SHA-256 integrity (no whole-file buffering in memory).
- **Hybrid file delivery** — direct P2P over WebRTC DataChannel for files from **5 MB**, with a seamless fallback to a blind relay **`/blob`** channel that resumes after an interruption, up to **2 GB**.
- **Hardware key vault** — the root and encryption keys live in **Android Keystore / StrongBox**, outside ordinary app preferences.
- **Hide-my-IP mode** for calls, **voice calls**, and a **Panic PIN** that wipes keys and turns the vault into noise.

The protocol, the relay and the client-side crypto are open: **https://github.com/SHIKARDOS/kon** — 61 in-app autotests plus 20 checks in the open package. The closed part is only the **VULAN** audio engine, which is not in any public repository.

---

## Screenshots

<p align="center">
  <img src="screenshots/player.jpg" width="260" alt="Now playing: Audiophile Analog Collection Vol. 1, DSD256">
  <img src="screenshots/radio-hires.jpg" width="260" alt="Hi-Res tab: FLAC radio stations">
</p>
<p align="center">
  <img src="screenshots/equalizer.jpg" width="640" alt="15-band equalizer with CRYSTAL and GRAVITY">
</p>

---

## Install

1. Open **[Releases](https://github.com/SHIKARDOS/shikardos-audio/releases/latest)** and download the `.apk` file, or use the direct links at the top of this page.
2. Open it on your phone. Android will ask whether apps may be installed from this source — allow it (this is the normal question for any app not from a store).
3. On first launch, grant access to music so the player can find your library.

Updates can be installed right inside the player: **Settings → Update**.
You can also track releases automatically with [Obtainium](https://github.com/ImranR98/Obtainium) — add this repository's URL.

**Using a USB DAC:** plug it in, allow USB access when Android asks, then turn on **VULAN** in Settings.

---

## Something not working?

Open an [issue](https://github.com/SHIKARDOS/shikardos-audio/issues) — English is fine. It helps a lot to attach the player log: open **Settings** and tap the item with the 🐞 bug icon — the player collects a log file and offers to share it. The log contains only what the player did in the last minutes; it leaves your phone only when you share it yourself.

---

## About

Made in Arkhipo‑Osipovka, a small village on the Black Sea coast. Every station in the lossless catalogue was checked by ear, and half of the features came from listeners' requests.

This repository hosts releases and documentation; the source code is not published.

### Third‑party components
SHIKARDOS AUDIO uses the following open‑source libraries, each built as a separate shared library:

| Component | License | Notes |
|---|---|---|
| [FFmpeg](https://ffmpeg.org) 7.1.1 (libavcodec, libavformat, libavutil, libswresample) | LGPL v3 or later | Official source, no GPL parts; see [licenses/ffmpeg](licenses/ffmpeg) |
| [libusb](https://libusb.info) 1.0.27 | LGPL v2.1 or later | See [licenses/libusb](licenses/libusb) |
| [Mbed TLS](https://www.trustedfirmware.org/projects/mbed-tls/) 3.6.7 | Apache 2.0 | [licenses/mbedtls](licenses/mbedtls) |
| [Oboe](https://github.com/google/oboe) | Apache 2.0 | [licenses/oboe](licenses/oboe) |

Details and how to obtain the corresponding source code: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
