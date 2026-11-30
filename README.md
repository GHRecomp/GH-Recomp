<div align="center">

<img src="docs/banner.png" alt="GH Recomp" width="100%">

# GH Recomp

**Ultimate: GHWoR, Guitar Hero III and Guitar Hero: Metallica, running natively on PC.**

Native Windows ports built by static recompilation, with one launcher for all three: up to 4K at 60 fps, a song
store inside the game, Spotify integration, online play, and hundreds of guest and custom characters.

[![Download](https://img.shields.io/badge/Download-latest%20release-2ea44f?style=for-the-badge)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=for-the-badge&logo=windows)](#requirements)
[![Bring your own game](https://img.shields.io/badge/Game%20files-bring%20your%20own-orange?style=for-the-badge)](#-getting-started)

</div>

---

> [!NOTE]
> **This isn't here for any recognition, or internet fame or personal gain.** No names, no credits, no tip jar. Nobody behind this needs a pat on the back, and
> nobody's asking for yours. It exists because these games deserve better than dying on 20-year-old hardware, and
> plenty of people don't have a working 360 and a plastic guitar lying around anymore.
>
> **Don't like it? Don't play it.** It's that simple. Just don't wreck it for the people who've been waiting years to
> pick these games up again. For some of them, this could be the way back into five-fret games: twenty years of
> songs, charts and games built by the community, and whatever comes next.

> [!IMPORTANT]
> **Yes, this was made with AI, and we're saying so up front.** A huge part of this project (the recompiled
> ports, the launcher, the store, the importers and this page) was built with Claude, Anthropic's AI. We're not
> hiding it, downplaying it or pretending otherwise. Judge it by how it plays.

> [!IMPORTANT]
> **No game files are included.** You need your own copies of the games. The download is the launcher and the
> ports only. Point the launcher at your own extracted discs and it does the rest.

<p align="center">
  <img src="docs/ghwor_gameplay_custom.jpg" width="100%" alt="Ultimate: GHWoR with custom characters">
</p>

## 🎮 The games

| Game | Status | Highlights |
|---|---|---|
| **Ultimate: GHWoR** | ✅ Playable | The song store, Spotify, custom songs, guest and custom characters, online |
| Guitar Hero III: Legends of Rock | ✅ Playable | Title Update 1, achievements, up to 4K |
| Guitar Hero: Metallica | ✅ Playable | Career, Quickplay, Band, Music Studio, a PC microphone for vocals |

---

## 🔥 Ultimate: GHWoR

*Guitar Hero: Warriors of Rock, rebuilt into the definitive version.*

<p align="center">
  <img src="docs/ghwor_gameplay.jpg" width="70%" alt="Ultimate: GHWoR gameplay">
</p>

### 🛒 The Music Store: tens of thousands of songs, inside the game

<p align="center">
  <img src="docs/ghwor_store.jpg" width="100%" alt="The Music Store">
</p>

The game's old Music Store is back from the dead, and it's better than it ever was. It's drawn in the game's own
style and played entirely with the guitar. No alt-tabbing, no browser, no copying folders around.

**Get there from anywhere**
- **Store on the main menu** opens it straight away.
- **Shop in the Quickplay+ song list** opens it without leaving your setlist. Back takes you straight back to the
  song list.
- **Download Similar Songs** on any song in the song list opens the store on songs like the one you were on.
- **No manual refresh, ever.** Close the store and the game scans your new songs and adds them to the song list on its
  own. Pick a downloaded song to play from the store, and the game takes you to Quickplay+ with the song list already
  on it.

**Find anything**
- **Bridge and RhythmVerse built in:** search the Chorus Encore library that Bridge uses, RhythmVerse's library, or
  Harmonix's official charts.
- **Search** by title, artist or album, typed with the strum. Results appear as you type.
- **Browse** All songs, **Genres**, **Decades** (the 1960s to the 2020s), **Popular** (songs in the charts right now
  that someone has charted), **For you** (more by the artists you already have, and artists like them) and your
  **Favourite bands**.
- **Exports:** the official Guitar Hero and Rock Band games' songs, as community-exported charts.
- **Filters** for your instrument, genre, decade, length and library, and **sorting** by title, artist, year, length
  or newest. Songs you already own can be hidden.
- **Every song's menu:** its other charts, more from the band, more like this song, the whole album, more by the
  same charter, or favourite the band.
- **Previews play as you scroll,** just like the game's own song list, and the game goes quiet while you browse.

**Download in bulk**
- **Download all:** every charted song in one of your Spotify playlists, queued in one press.
- **A real download queue:** songs download and convert in the background while you keep browsing. Cancel, retry,
  or remove any of them.
- **Everything is converted for you,** with lip sync, animations, cameras and lighting (see below), and ready the
  moment you leave the store.

<p align="center">
  <img src="docs/ghwor_store_results.jpg" width="70%" alt="Store search results">
</p>

### 📂 My Songs: a full song manager in the game
- **Every custom song you have,** in one list, inside the store.
- **Custom folders (sources):** make your own headings in the game's song list and move songs into them. Each one can
  be renamed and reordered, and given an icon from the built-in source icon pack or a picture of your own.
- **Move, hide or delete songs,** one at a time or many at once. Mark the ones you want and act on all of them
  together.
- **Hide a song from the song list** without deleting it, and bring it back any time.
- **Play any song straight from My Songs.**
- **Share songs with a friend** or **challenge them** to beat your score on one.
- **The same manager in the launcher:** search your songs, make sources, move songs between them, and convert Clone
  Hero songs or whole archives in one click.

### 🎧 Spotify integration
- **Your Liked Songs and playlists, as a store shelf:** every song in them that has a chart, ready to download.
- **Pick a playlist** or browse them all, with their covers and song counts.
- **Private by design:** you sign in through your own Spotify developer app in your browser. There's no password in the
  launcher and no shared key.

> [!NOTE]
> **Big playlists take a while the first time.** Every artist in your Spotify lists is looked up in the chart
> libraries, and those libraries limit how fast anyone can search them: Chorus Encore (Bridge's library) answers about
> 50 searches a minute, and RhythmVerse is asked at most once a second. The store paces itself to stay under those
> limits instead of getting blocked, so a few hundred songs can take a few minutes. What it finds is remembered for a
> week, so opening the same lists again is quick. If a library asks it to slow down, give it a minute and try again.

<details>
<summary><b>Setting up Spotify</b></summary>

1. Keep **Experimental features** on. They're on by default; the switch is in Global settings → Launcher.
2. At [developer.spotify.com](https://developer.spotify.com/dashboard), create an app with the **Web API**, and add the
   redirect URI `http://127.0.0.1:43821/callback`.
3. In the launcher, open Warriors of Rock's **Settings → Game**, paste the app's **Client ID** under Spotify, press
   **Link Spotify** and sign in.

Spotify only lets apps in development mode have five users, and the app's owner needs Premium.
</details>

### 🎸 Every custom song plays like an official one
- **Clone Hero and Rock Band songs** (`.sng`, `notes.mid`, `.chart`, or whole `.zip`/`.7z`/`.rar` archives) become
  real Ultimate: GHWoR songs.
- **Auto-mapped lip sync:** the singer mouths every word, from the song's lyrics. Songs without lyrics are lip-synced
  straight from the singer's voice by AI trained on real charted songs.
- **Custom animations, made for every song:** the band plays along with their own animations and fretting hands, with
  cameras and a lighting show, all generated automatically from the chart.
- **Harmonies,** sung by the guitarist and the bassist.
- **AI stem separation:** a song with a single audio track is split into its parts, so a missed note mutes the guitar
  as it does on disc.
- **Show Lyrics, Star Power % and Time Remaining** in the band lobby's Extras.
- **Notes under a held sustain** can be hit, open notes too.
- **Built for huge libraries:** 25,000 songs list and play, and the song list opens in seconds.

### 🧑‍🎤 Every character, in one game
- **86 guest rockers** from Guitar Hero III, Aerosmith, World Tour, Metallica, Smash Hits, Guitar Hero 5, Band Hero
  and Van Halen, converted from **your own discs**.
- **The Character Importer** (launcher → Characters): GHWT:DE character packages and rigged models (FBX, glTF, .blend),
  many at once, straight from downloaded archives, sorted into your own folders in Select Rocker. Blender and
  everything else it needs come bundled, so it works out of the box.
- **Fortnite skins (experimental):** some rigged Fortnite skins have been imported and played successfully. Not every
  skin will work, and results vary from model to model, so treat it as experimental.
- **Room for hundreds of characters:** the engine's file limit is raised from 10,000 to 40,000, so big rosters no
  longer crash Select Rocker.
- **Lip sync that looks right:** imported, Guitar Hero III and Aerosmith characters sing with their own lips, mouth
  corners and cheeks, not a hinged jaw.

### 🌍 Online
- Play the game's own online modes with friends. Hosting sets up your router automatically (UPnP).
- **Friends list and invites:** see who's online and what they're playing, then join or invite in one click.

---

## 🤘 Guitar Hero III: Legends of Rock

<p align="center">
  <img src="docs/gh3_menu.jpg" width="80%" alt="Guitar Hero III">
</p>

- **Title Update 1,** applied in memory from your own update file. Your disc is never changed.
- **Up to 4K at a locked 60 fps,** with FXAA and texture filtering.
- **Achievements,** with popups in the game's own style.
- **Guitars:** wired, wireless and modern controllers, with live rebinding.

---

## ⚡ Guitar Hero: Metallica

<p align="center">
  <img src="docs/ghm_gameplay.jpg" width="49%" alt="Guitar Hero: Metallica">
  <img src="docs/ghm_gameplay2.jpg" width="49%" alt="Guitar Hero: Metallica">
</p>

- **The whole game:** Career, Quickplay, Band and Music Studio.
- **Sing with a PC microphone.**
- **Smooth and in sync:** the highway, band and camera move evenly every frame, and the chart stays with the music
  even when your PC hitches.
- **Up to 4K at a locked 60 fps,** with achievements in the game's own style.

<p align="center">
  <img src="docs/ghm_menu.jpg" width="60%" alt="Guitar Hero: Metallica's menu">
</p>

---

## 🖥️ The launcher

<p align="center">
  <img src="docs/launcher_wor.png" width="49%" alt="The launcher">
  <img src="docs/launcher_tv_2.jpg" width="49%" alt="TV mode">
</p>

- **Set up each game in seconds:** point it at your disc and it checks it's the right one.
- **Profiles:** everyone who plays gets their own saves, achievements and time played in every game. Songs, DLC and
  settings are shared.
- **TV mode:** run it from the couch with a controller or a guitar.
- **Your songs, your way:** search, sort and group your custom songs, and convert Clone Hero songs in one click.
- **A Guide** (F1 or the controller's Guide button) with your achievements, over any of the games.

### 🔍 Upscaling for every GPU
Each game's **Settings → Graphics** has an **Upscaling** option: **Quality, Balanced, Performance and Ultra
Performance**. The game is drawn at a lower resolution and sharpened up to your screen by **NVIDIA Image Scaling**,
so weaker PCs and handhelds get higher frame rates at 1440p and 4K. It works on NVIDIA, AMD and Intel graphics.

| Mode | Drawn at | At 4K |
|---|---|---|
| Quality | 67% | 1440p |
| Balanced | 58% | ~1260p |
| Performance | 50% | 1080p |
| Ultra Performance | 33% | 720p |

The games never draw below their own 720p, so the modes make the biggest difference at 1440p and 4K.

### 🧪 Experimental features
On by default, and less tested than the rest. You can turn them off in the welcome screen when the launcher first
opens, or any time in Global settings → Launcher → Experimental features:
- Guest rockers and custom characters
- Other Guitar Hero games' venues in Ultimate: GHWoR
- **Pro Drums**, 4-Lane Drums, the Rock Band kit and MIDI drums
- **The party song list:** a web page where your guests queue songs from their phones
- The store's Spotify shelf
- The Rock Band **Stage Kit** light show

Saves stay valid whether they're on or off.

---

## 🛠️ What's new in this release

- **New:** Upscaling with NVIDIA Image Scaling in all three games: Quality, Balanced, Performance and Ultra Performance.
- **New:** download songs inside Ultimate: GHWoR from the **Store** on the main menu or the Quickplay+ song list, with
  Bridge and RhythmVerse built in. New songs are scanned in automatically.
- **New:** My Songs, a song manager in the game, with custom folders, hide, move and delete.
- **New:** profiles, each with their own saves, achievements and time played.
- **New:** custom characters and the Character Importer, with folders and pages in Select Rocker.
- **New:** the launcher's new look, TV mode, and a welcome screen with what's new.
- **New:** set your name and upload your own gamer picture the first time you open the launcher.
- **New:** in Ultimate: GHWoR you can hit notes under a held sustain, open notes too.
- **Fixed:** Select Rocker could freeze on its loading screen and crash with a large character list.
- **Fixed:** Guitar Hero III and Aerosmith guests' mouths stayed shut while their chins stretched when they sang.
- **Fixed:** women's GHWT:DE character packages imported as men. The Character Importer now asks Man or Woman for
  every character its package doesn't decide, with big buttons you can't miss.
- **Fixed:** Guitar Hero: Metallica's highway and band juddered at 60 fps, and the chart could drift from the music
  on slower PCs.
- **Fixed:** Johnny Cash and Taylor Swift's second look reached for a microphone that wasn't there.
- **Fixed:** controllers keep their player when another one connects.
- **Fixed:** achievements and time played follow the profile that's signed in.
- **Fixed:** a loud static noise after a crash.

### Known issues
- Ultimate: GHWoR can, rarely, stay on its LOADING screen between songs (about 1 venue change in 35).
- A crash was reported going into the store from the Quickplay+ song list and coming back. If it happens to you,
  please report it with your log (see the FAQ).

## 📦 What's in the download

The ports and the launcher, plus a few third-party tools. They're only there for the **Character Importer**,
so importing characters works straight away with nothing extra to install:

| Tool | Why it's included | Licence |
|---|---|---|
| [Blender](https://www.blender.org) | Reads and converts the 3D models you import | GPL ([source](https://download.blender.org/source/)) |
| [scipy](https://scipy.org) and [Pillow](https://python-pillow.org) | Fit models to the game's skeleton and convert their textures | BSD and MIT-CMU |
| NXTools (Blender add-on) | Reads GHWT:DE character packages. All credit to its authors | Its authors' |

The Upscaling setting uses the **NVIDIA Image Scaling SDK** (MIT), built into the games.

That's why the download is bigger than the games themselves need. `THIRD-PARTY.txt` in the zip lists them all.

## 🚀 Getting started

1. **Download** the latest release and unzip it anywhere.
2. **Run `GH Recomp Launcher.exe`.**
3. **Choose a game and point it at your own extracted disc,** the folder with `default.xex`. The launcher checks it's
   the right game.
4. *(Optional)* Add Title Update 1 for Guitar Hero III, your DLC folders, and the other Guitar Hero discs to get their
   guest rockers in Ultimate: GHWoR.
5. **Press Play.**

### Requirements
- Windows 10 or 11, 64-bit
- A Direct3D 12 graphics card
- Your own copies of the games

Everything else comes in the download, including everything the Character Importer runs on: Blender, its Python
packages and the NXTools add-on. There's nothing else to install.

## ❓ FAQ

<details>
<summary><b>Where do I get the game files?</b></summary>

From your own discs. Nothing from the games is included or provided here, and requests for game files will be closed.
</details>

<details>
<summary><b>Is the source code available?</b></summary>

Not at the moment. Releases are published here.
</details>

<details>
<summary><b>Why does Spotify need my own developer app?</b></summary>

Spotify only lets new apps sign in their own users. Making your own takes a minute and keeps your account between you
and Spotify. The launcher never sees your password.
</details>

<details>
<summary><b>My guitar isn't detected</b></summary>

Open the launcher's Controls page. It has a live input test and lets you rebind every button.
</details>

<details>
<summary><b>How do I report a bug?</b></summary>

Open an issue and attach `gh3.log` from the game's folder (the launcher's **Open the log** opens it). If the game
crashed, also attach the `gh3.dmp` file next to it.
</details>

## 🤝 Contributors

- **[Claude](https://www.anthropic.com/claude)** (Anthropic's AI): code, tools and this page, alongside the
  project's human contributors, who'd rather stay anonymous.

## ⚖️ Legal

No game discs, assets or data files are included: the ports read everything from your own copies. Guitar Hero is
a trademark of its respective owners, and this project isn't affiliated with or endorsed by them. Spotify is a
trademark of Spotify AB. You must own the games you play.

<div align="center">
<sub>Made by fans, for fans. 🤘</sub>
</div>
