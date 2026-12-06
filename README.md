<p align="center">
  <img src="docs/icon.png" width="160" alt="Popcorn icon">
</p>

<h1 align="center">Popcorn</h1>

<p align="center">
  <b>Your movies and shows, on every screen.</b><br>
  A home media server for your Mac: point it at your folders and it turns them into a library with posters, and plays everything.
</p>

<p align="center">
  <a href="https://github.com/kakhaliel/Popcorn-Releases/releases/latest/download/Popcorn.dmg"><img alt="Download for macOS" src="https://img.shields.io/badge/Download-macOS-F43F5E?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

<p align="center">
  <img alt="macOS 26+" src="https://img.shields.io/badge/macOS-26%2B-F43F5E?style=flat-square">
  <img alt="Apple Silicon and Intel" src="https://img.shields.io/badge/Apple%20Silicon%20%2B%20Intel-universal-F43F5E?style=flat-square">
  <img alt="Latest release" src="https://img.shields.io/github/v/release/kakhaliel/Popcorn-Releases?style=flat-square&color=F43F5E">
</p>

<p align="center">
  <img src="docs/hero.png" alt="Popcorn's home screen">
</p>

## Download

Get **[Popcorn.dmg](https://github.com/kakhaliel/Popcorn-Releases/releases/latest/download/Popcorn.dmg)** (latest version) or pick a version on the [Releases](https://github.com/kakhaliel/Popcorn-Releases/releases) page.

## Features

### Your folders become a library
Add your Movies and TV folders. Popcorn finds every film and episode, matches it with posters, backdrops,
descriptions and ratings, and keeps watching the folders for new files. Shows are grouped by season.

<p align="center"><img src="docs/library.png" alt="The Movies library"></p>

### Plays everything
MP4 and MOV play as they are. MKV, AVI, HEVC, AC3 and the rest are converted while you watch, using your
Mac's hardware video encoder, so even a big file starts in seconds and you can jump anywhere in it.
FFmpeg is built in: nothing else to install.

### Pick up where you left off
Continue Watching remembers where you stopped. When an episode ends, the next one starts by itself, with a
small "Up Next" card to cancel it; the home screen offers the next episode of the show you're watching.

### Arabic and international films
Arabic films and shows get their Arabic titles and descriptions, with their own row on the home screen and an
All / Arabic / International filter in the library.

### Who made it, and what people think
Every film and show page lists the director and writers (or the show's creators), the top cast with their
photos, the TMDB rating and reviews: tap one to read it in full.

### Fix it by hand
Wrong match? Use **Edit → Fix Match** to search for the right title. **Change Poster** and **Change Background**
let you pick another picture, or use one of your own.

### Runs quietly in the menu bar
Close the window and Popcorn keeps serving from the menu bar, ready for other screens at home.

<p align="center"><img src="docs/settings.png" width="660" alt="Popcorn Settings on the Mac"></p>

## Install

1. Open `Popcorn.dmg` and drag **Popcorn** into **Applications**.
2. Open Popcorn. The first time, macOS says it can't check the app: click **Done**, then go to **System Settings → Privacy & Security** and click **Open Anyway**. (Popcorn is signed ad-hoc, without an Apple Developer ID.)
3. Open **Popcorn → Settings…** (⌘,). In **Library**, add your Movies and TV folders. For posters and descriptions, paste a free API key from [themoviedb.org](https://www.themoviedb.org/settings/api) in **Server**.

Popcorn lives in the Dock while its window is open, and in the menu bar after you close it. To quit it fully, use **Quit Popcorn** in the menu bar icon's menu.

<p align="center"><img src="docs/install.png" width="660" alt="The Popcorn installer window"></p>

## Permissions

| Permission | Why |
|---|---|
| Files in Downloads, Documents, Desktop or external drives | To read your movies when a library folder is there. macOS asks again after each update, because Popcorn is signed ad-hoc. |
| Local Network | So other screens at home can find this Mac's server. |

Popcorn looks up titles on TMDB (with your own key) and checks this page for updates. Your files stay on your Mac
and are never uploaded anywhere.

## Requirements

macOS 26 or newer, Apple Silicon or Intel.

## What's new

See [CHANGELOG.md](CHANGELOG.md).

---

This repository holds releases only; the source code is private.
Movie and show information and artwork from TMDB. This product uses the TMDB API but is not endorsed or certified by TMDB.
Popcorn includes FFmpeg (ffmpeg.org), licensed under the LGPL 2.1.

<p align="center">
  Developed by <a href="https://khalidkhalil.dev">Khalid Khalil</a> · info@khalidkhalil.dev · © 2026 Khalid Khalil
</p>
