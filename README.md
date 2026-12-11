<div align="center">

<img src="docs/assets/logo.png" alt="Word Miss Karaoke" width="460" />

### Sing along. Catch the missing words. Learn a language one song at a time. 🎶

<img src="https://readme-typing-svg.demolab.com?font=Fredoka&weight=600&size=22&duration=2600&pause=900&color=FF2E97&center=true&vCenter=true&width=560&lines=Pick+a+song+you+love;Watch+the+lyrics+light+up;Fill+in+the+missing+word;Climb+the+leaderboard" alt="Pick a song you love. Watch the lyrics light up. Fill in the missing word. Climb the leaderboard." />

<br/>

![Version](https://img.shields.io/badge/version-0.9.0-FF2E97?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows-7B2FF7?style=for-the-badge)
![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![Svelte](https://img.shields.io/badge/Svelte-5-FF3E00?style=for-the-badge&logo=svelte&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)

<br/>

<a href="../../releases/latest">
  <img src="https://img.shields.io/badge/⬇%20Download%20for%20Windows-FFD60A?style=for-the-badge&labelColor=FFD60A&color=FFD60A" alt="Download for Windows" height="42" />
</a>

<br/><br/>

[✨ Highlights](#-highlights) ·
[🕹️ How to play](#️-how-to-play) ·
[🎚️ Levels](#️-difficulty-levels) ·
[📥 Install](#-install) ·
[🛠️ Build](#️-build-from-source) ·
[❓ FAQ](#-faq)

</div>

<!--
📸 Tip: drop a screenshot or GIF of the practice screen here, for example:
<p align="center"><img src="docs/assets/screenshot-practice.png" width="720" alt="Practice screen" /></p>
-->

---

## 🎤 What is Word Miss Karaoke?

**Word Miss Karaoke** turns the songs you love into a listening game. Pick a track, and the app plays it with perfectly timed lyrics — but some words go missing. Listen closely, fill in the blanks, and rack up points while your ear for English gets sharper with every chorus.

Stuck on a word? Reveal it and translate it into your own language right there on the lyric line. 🌍

---

## ✨ Highlights

<table>
  <tr>
    <td align="center" width="33%">
      <h3>🎵</h3>
      <b>Any song you like</b><br/>
      <sub>Search by song or artist, or browse six Vevo Top 10 carousels</sub>
    </td>
    <td align="center" width="33%">
      <h3>📝</h3>
      <b>Lyrics in perfect sync</b><br/>
      <sub>Timestamped YouTube captions, with LRCLIB as a backup</sub>
    </td>
    <td align="center" width="33%">
      <h3>🧩</h3>
      <b>Fill the gaps</b><br/>
      <sub>Multiple choice or type it yourself, from Beginner to Expert</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <h3>🌍</h3>
      <b>Translate as you sing</b><br/>
      <sub>See any revealed word in your language, powered by Puter</sub>
    </td>
    <td align="center" width="33%">
      <h3>🏆</h3>
      <b>Leaderboards</b><br/>
      <sub>Save named scores per song and chase the top spot</sub>
    </td>
    <td align="center" width="33%">
      <h3>📴</h3>
      <b>Offline library</b><br/>
      <sub>Downloaded songs play anywhere, no internet needed</sub>
    </td>
  </tr>
</table>

---

## 🕹️ How to play

```mermaid
flowchart LR
    A["🔎 Find a song"] --> B["🎚️ Pick a level"]
    B --> C["🎤 Sing along"]
    C --> D["🧩 Fill the blanks"]
    D --> E["🏆 Save your score"]
    classDef step fill:#7B2FF7,stroke:#FF2E97,stroke-width:3px,color:#ffffff,font-weight:bold
    class A,B,C,D,E step
```

1. **Find a song** — type a song or artist into the search field and pick a suggestion, or hit **Practice** on any card in the Vevo Top 10 carousels.
2. **Let it load** — a waveform loading screen appears while the app grabs the audio, synced lyrics and cover art.
3. **Choose your level** — the practice settings pop up so you can pick a difficulty or build your own.
4. **Sing and watch** — the lyrics roll by five lines at a time, turning white as each word is sung. A pulsing pink **?** marks every missing word.
5. **Fill the blank** — choose an answer or type it in. Answer early and the music keeps going; answer at the pause and the line replays with your word in place. Correct answers glow pink 💗
6. **Take a bow** — end the session to see your completion and points, then save a named score to that song's leaderboard.

---

## 🎚️ Difficulty levels

| Level | Missing words per line | Sentence challenges |
| :-- | :--: | :--: |
| 🟢 **Beginner** | 1 | — |
| 🔵 **Intermediate** | up to 2 | — |
| 🟣 **Advanced** | up to 2 | ✅ |
| 🔴 **Expert** | up to 2 | ✅ |
| 🛠️ **Custom** | you decide | you decide |

With **Custom**, you set the challenge type, blanks per line, the minimum word or sentence length, and how many lines to leave between challenges.

> 💡 **Scoring:** every correct answer earns points. A revealed or skipped answer turns red and scores nothing — but any other blanks you got right on the same line still count.

---

## 🌈 Feature tour

### 🔎 Find music your way
- **One search box** for songs and artists, with instant Deezer suggestions that fill in the title and artist for you.
- **Six Vevo Top 10 playlists** load at startup, shown in endless horizontal carousels with full video cards and inline previews.
- Tap **Practice** on a video and the app matches it on Deezer, then fetches a clean audio track and synced lyrics behind a focused loading screen.

### 📝 Lyrics that keep time
- Timestamped YouTube captions come first; if they aren't available, the app falls back to synced lyrics from **LRCLIB** (and retries without "official video" labels or featured-artist credits).
- Stage directions like `(upbeat rock music)` are stripped out, so you only see the words that are sung.
- Songs with older cached LRCLIB lyrics are refreshed from YouTube captions when you select them.

### 🌍 Translate as you learn
Sign in to **Puter** from your Profile, choose a target language, and tap translate on any revealed word. The translation appears right beside it.

### 🎛️ Player controls

| Control | What it does |
| :-- | :-- |
| ⏯️ **Play / Pause** | Take a breather or jump back in |
| ⏮️ **Back** | Return to the start of the current line — press again for the previous line |
| ⏭️ **Skip** | Move on to the next line |
| 🎚️ **Seek** | Scrub anywhere in the song; lyrics and challenges follow along |

### ⏸️ Pick up where you left off
- Close a practice session to pause it — it lands in the Library's **Continue** playlist.
- Keep several songs on hold at once; each remembers its playback position, settings and challenge progress.
- Choose **End Practice** when you're done, and the song leaves the Continue list.

### 🏆 Scores, stars and leaderboards
- The **trophy page** lists every song you've scored and opens its ranked results.
- **Home** shows the top player and score for every song with saved results.
- ⭐ **Star** songs from the player or the selected-song card — your starred tracks become Home's **Popular Songs**.
- Leaderboards are stored separately from your library, so deleting a song keeps its scores, and downloading it again brings them back. You can also clear all leaderboards from Profile without touching your songs.

### 📚 Your offline library
- Audio and lyrics are cached, so library songs play even without an internet connection.
- Release artwork is found through **MusicBrainz** and the **Cover Art Archive** and saved alongside each song.
- One delete button removes a song's record, audio, lyrics and cover art together, and tidies up any empty folders.

### 🔔 Notifications and updates
- A **Profile inbox** with an unread count, scroll-to-read messages and delete.
- The app checks GitHub Releases for **signed updates** and installs them in one click with a passive Windows installer.
- Not ready to update? Dismiss the prompt and the update and changelog wait for you in Notifications. Failed checks show up there too, with a **Retry** button instead of a popup.

### 📱 Looks great at any size
Designed mobile-first, it stretches to fill the full desktop window and switches to a compact navigation menu at mobile widths.

<details>
<summary><b>🛡️ Under the hood: how downloads stay clean</b></summary>
<br/>

- Every download happens in its own **temporary staging folder** and is decoded with ffmpeg before it's allowed into your library. Partial or corrupt downloads are cleaned up automatically.
- Older audio caches in unsupported formats are removed and redownloaded as browser-compatible MP3.
- If a song's lyrics can't be found, or its audio fails validation, you get a friendly prompt to pick another song. The app removes that song's media and library entry but keeps its leaderboard for a future redownload.
- Online tasks like playlist loading and update checks run in the background and never block startup. Network errors only appear once you start a download.
- MusicBrainz requests are spaced at least two seconds apart. Temporary HTTP errors respect `Retry-After` and use jittered exponential backoff, and cover art retries quietly in the background.
- Validated audio is stored in the app data directory:

```text
<app data>/
└── audio/
    └── <artist>/
        └── <song>.mp3
```

</details>

---

## 📥 Install

1. Head to the [**latest release**](../../releases/latest).
2. Download the Windows installer.
3. Run it and start singing! 🎉

From then on the app keeps itself up to date — new versions show up in **Profile → Notifications**.

> 🪟 Word Miss Karaoke currently runs on **Windows**. You'll need an internet connection to find and download songs; anything already in your library plays offline.

---

## 🛠️ Build from source

**You'll need:**

- 🦀 [Rust](https://www.rust-lang.org/tools/install) (stable)
- 🟢 [Node.js](https://nodejs.org/) (LTS)
- 🧱 The [Tauri 2 prerequisites for Windows](https://v2.tauri.app/start/prerequisites/) (Microsoft C++ Build Tools and WebView2)
- 🎞️ [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://ffmpeg.org/) available on your `PATH`

**Then:**

```bash
# Clone the repo
git clone https://github.com/<your-username>/word-miss-karaoke.git
cd word-miss-karaoke

# Install dependencies
npm install

# Run in development mode
npm run tauri dev

# Build a release installer
npm run tauri build
```

The finished installer lands in `src-tauri/target/release/bundle/`.

---

## 🧰 Tech stack

| Part | Built with |
| :-- | :-- |
| 🖥️ Desktop shell | Tauri 2 + Rust |
| 🎨 Interface | SvelteKit, Svelte 5 and TypeScript |
| 🎧 Audio | yt-dlp + ffmpeg |
| 📝 Lyrics | YouTube timestamped captions, LRCLIB |
| 🔎 Song suggestions | Deezer |
| 🖼️ Cover art | MusicBrainz + Cover Art Archive |
| 🌍 Translations | Puter |

---

## ❓ FAQ

<details>
<summary><b>Do I need to be online?</b></summary>
<br/>
Only to find and download new songs, check for updates, and translate words. Songs already in your library play completely offline.
</details>

<details>
<summary><b>What happens if a song has no lyrics?</b></summary>
<br/>
You'll see a friendly prompt to choose another song. The app cleans up that song's files automatically, so nothing half-finished is left behind.
</details>

<details>
<summary><b>Will deleting a song erase my scores?</b></summary>
<br/>
Nope! Leaderboards are kept separately. Download the song again and its scores come right back.
</details>

<details>
<summary><b>Why do I need to sign in to Puter?</b></summary>
<br/>
Word translations run through Puter, so a Puter sign-in is needed to use the translate button. Everything else works without it.
</details>

---

## 💌 A friendly note

Word Miss Karaoke is a personal language-learning project. Audio, lyrics, artwork and metadata come from third-party services, so please use it for your own practice and respect the rights of artists and the terms of those services. This project isn't affiliated with YouTube, Vevo, Deezer, LRCLIB, MusicBrainz, the Cover Art Archive or Puter.

---

<div align="center">

<img src="docs/assets/icon.png" alt="Word Miss Karaoke icon" width="110" />

**Made with 💜, 🎤 and a whole lot of missing words.**

<sub>[⬆ Back to top](#-what-is-word-miss-karaoke)</sub>

</div>
