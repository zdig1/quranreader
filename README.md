<p align="center">
  <img src="media/icon-192.png" width="120" alt="Quran Reader">
</p>

<h1 align="center">Quran Reader</h1>

<p align="center">
  <em>A free and open-source Quran reading project for Android and Web.</em>
</p>

<p align="center">
  <a href="https://github.com/zdig1/quranreader/releases/latest">
    <img src="https://img.shields.io/github/v/release/zdig1/quranreader?label=version&color=2e7d32" alt="Release">
  </a>
  <img src="https://img.shields.io/badge/License-GPLv3-blue.svg" alt="License: GPL v3">
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20Web-green.svg" alt="Platform">
  <a href="https://github.com/zdig1/quranreader/releases">
    <img src="https://img.shields.io/github/downloads/zdig1/quranreader/total?color=2e7d32" alt="Downloads">
  </a>
  <a href="https://github.com/zdig1/quranreader/stargazers">
    <img src="https://img.shields.io/github/stars/zdig1/quranreader?style=social" alt="Stars">
  </a>
</p>

> **Latest version:** v1.1.5 — see the [release notes](https://github.com/zdig1/quranreader/releases/latest).

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Available Applications](#available-applications)
- [Platforms](#platforms)
- [Installation](#installation)
- [Development](#development)
- [Screenshots](#screenshots)
- [Repository Structure](#repository-structure)
- [Roadmap](#roadmap)
- [Technologies](#technologies)
- [License](#license)
- [Credits](#credits)
- [Contributing](#contributing)
- [Security](#security)
- [Links](#links)

---

## Overview

**Quran Reader** is a lightweight application suite designed to make reading and studying the Holy Quran accessible, with support for multiple Quranic recitations (Riwayat).

The goal is to provide a **clear, uncluttered, offline, ad-free and tracking-free** reading experience — for serene daily use.

<p align="center">
  <img src="https://raw.githubusercontent.com/zdig1/quranreader/main/media/Screenshot.webp" alt="Quran Reader preview" width="600">
</p>

---

## Features

- **Multiple Riwayat:** Hafs, Warsh and Qalun.
- **High-resolution Mushaf:** Clear Quran pages for comfortable reading.
- **Offline reading:** Access Quran pages without an internet connection.
- **Quran search:** Search for verses and Quranic text.
- **Tafsir:** Integrated Al-Muyassar interpretation.
- **Bookmarks:** Save your reading progress and favorite verses.
- **Reading statistics:** Track your reading activity.
- **Night mode:** Comfortable reading in low-light environments.
- **Audio recitation:** Listen to Quran recitations online + **offline download** of surahs.
- **Sleep timer:** Automatically stop playback after a delay.
- **Memorization (تكرار وحفظ):** Structured repetition per verse and per passage.
- **Fine settings:** Text size, font type, theme (light / sepia / night).
- **Export / Import:** JSON backup of your user data.

---

## Available Applications

The project provides different versions for reading the Quran:
## Available Applications

Quran Reader is available in three riwayat. **This repository hosts the Hafs version.**

| Application | Riwaya | Where to get it |
|---|---|---|
| **Hafs** | حفص عن عاصم | **[This repository](https://github.com/zdig1/quranreader)** — [Releases](https://github.com/zdig1/quranreader/releases) |
| **Warsh** | ورش عن نافع | [Project website](https://quran-58c7cd.gitlab.io/) |
| **Qalun** | قالون عن نافع | [Project website](https://quran-58c7cd.gitlab.io/) |
---

## Platforms

- **Android (APK)** — via [Releases](https://github.com/zdig1/quranreader/releases)
- **Web application** — on [GitHub Pages](https://zdig1.github.io/quranreader/)
- **iOS** — see the [PWA installation guide](https://quran-58c7cd.gitlab.io/webapp.html)

---

## Installation

### Android (APK)

1. Download the latest APK from [Releases](https://github.com/zdig1/quranreader/releases/latest).
2. Allow installation from unknown sources (Settings → Security).
3. Install and open the application.

> For **Warsh** and **Qalun** APKs, see the [project website](https://quran-58c7cd.gitlab.io/).


### Web

Open directly: **https://zdig1.github.io/quranreader/**

### iOS

See the dedicated guide: **https://quran-58c7cd.gitlab.io/webapp.html**

---

## Development

### Requirements

- [Node.js](https://nodejs.org/) (for the local server)
- [Apache Cordova](https://cordova.apache.org/) (for Android builds)

### Run Locally (Web)

```bash
git clone https://github.com/zdig1/quranreader.git
cd quranreader

# Option 1 — Node
npx serve .

# Option 2 — Python
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

### Build for Android (Cordova)

```bash
npm install -g cordova
cordova platform add android
cordova build android
```

### Main Modules

| File | Role |
|---|---|
| `bootstrap.js` | Ordered module loading |
| `main.js` | Entry point, app initialization |
| `reader.js` | Mushaf page rendering |
| `overlays.js` | Overlays (surahs, juz, bookmarks, tafsir, etc.) |
| `settings.js` | Settings screen |
| `audio.js` | Audio player |
| `audio-offline.js` | Offline download management |
| `calculator.js` | Calculations (juz, hizb, sajda, pages) |
| `context-menu.js` | Per-verse context menu |
| `stats.js` | Reading statistics |
| `tafsir-search.js` | Search and tafsir |
| `ui-kit.js` | Shared UI helpers |
| `version.js` | App version |

---

## Screenshots

| Reading | Night mode | Audio |
|---|---|---|
| ![Reading](https://quran-58c7cd.gitlab.io/images/0.webp) | ![Night](https://quran-58c7cd.gitlab.io/images/2.webp) | ![Audio](https://quran-58c7cd.gitlab.io/images/m6.webp) |

| Search | Tafsir | Statistics |
|---|---|---|
| ![Search](https://quran-58c7cd.gitlab.io/images/m8.webp) | ![Tafsir](https://quran-58c7cd.gitlab.io/images/m9.webp) | ![Stats](https://quran-58c7cd.gitlab.io/images/m5.webp) |

---

## Repository Structure

```
quranreader/
├── data/                 # JSON data (verses, tafsir, index, etc.)
├── media/                # Images, icons, fonts
├── quran_pages/          # Mushaf page images
├── audio.js              # Audio player
├── audio-offline.js      # Offline audio downloads
├── bootstrap.js          # Module loader
├── calculator.js         # Juz, hizb, sajda, page calculations
├── context-menu.js       # Per-verse context menu
├── index.html            # Application entry point
├── main.js               # App initialization
├── manifest.webmanifest  # PWA manifest
├── overlays.js           # Overlays (surahs, juz, bookmarks, tafsir…)
├── reader.js             # Mushaf rendering
├── settings.js           # Settings screen
├── stats.js              # Reading statistics
├── style.css             # Stylesheet
├── sw.js                 # Service Worker (offline cache)
├── tafsir-search.js      # Search & tafsir
├── ui-kit.js             # Shared UI helpers
├── version.js            # App version
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
└── README.md
```

---

## Roadmap

- [x] Hafs, Warsh, Qalun
- [x] Offline reading
- [x] Quran search
- [x] Tafsir Al-Muyassar
- [x] Audio (online)
- [x] Offline audio (surah download)
- [x] Structured memorization (verse / passage repetition)
- [x] Sleep timer
- [x] Night / sepia mode
- [x] Export / Import of user data
- [ ] Continuous accessibility improvements

---

## Technologies

- **Apache Cordova** — Android packaging
- **HTML5 / CSS3 / vanilla JavaScript**
- **IndexedDB** — offline storage (downloaded audio)
- **Service Worker** — PWA cache
- **PWA** — installable on iOS / Android / Desktop

---

## License

The source code is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

See the [LICENSE](LICENSE) file for details.

> Third-party Quranic resources, Mushaf images, translations and audio recordings may be subject to separate licenses and distribution conditions.

---

## Credits

- **Quranic text:** [Quran.ksu.edu.sa](https://quran.ksu.edu.sa/) — King Saud University
- **Mushaf Hafs & Warsh:** [Dar Al-Maarifa](https://easyquran.com/)
- **Mushaf Qalun:** [Noumam Edition](https://www.noumam.tn/)
- **Tafsir:** Al-Muyassar
- **Audio recitations:** [EveryAyah.com](https://everyayah.com/)
- **Fonts:** UthmanicHafs, NotoKufiArabic

Please refer to the original providers for their respective terms of use.

---

## Contributing

Contributions, bug reports and suggestions are welcome.

1. **Fork** the project
2. **Create a branch** (`git checkout -b feature/my-feature`)
3. **Commit** your changes (`git commit -m 'Add some feature'`)
4. **Push** (`git push origin feature/my-feature`)
5. **Open a Pull Request**

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

> If you find a bug or have an idea for improvement, open an [issue](https://github.com/zdig1/quranreader/issues) or submit a Pull Request.

---

## Security

To report a vulnerability, please follow [SECURITY.md](SECURITY.md).

---

## Links

- **Website:** https://quran-58c7cd.gitlab.io/
- **GitHub:** https://github.com/zdig1/quranreader
- **Releases:** https://github.com/zdig1/quranreader/releases
- **Web application:** https://zdig1.github.io/quranreader/

---

<p align="center">
  <strong>Free software for everyone.</strong><br>
  <em>GDZ 🍉</em>
</p>
