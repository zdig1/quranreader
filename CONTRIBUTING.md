# Contributing to Quran Reader

Thank you for considering contributing to **Quran Reader**!  
This project is free software, and every contribution — code, documentation, translations, bug reports, or suggestions — is welcome.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [What Is Out of Scope](#what-is-out-of-scope)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Code Guidelines](#code-guidelines)
- [Commit Messages](#commit-messages)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Reporting Bugs](#reporting-bugs)
- [Reporting Security Issues](#reporting-security-issues)
- [Licensing](#licensing)
- [Recognition](#recognition)

## Code of Conduct

By participating in this project, you agree to treat others with respect and kindness. Harassment, discrimination, or abusive behavior will not be tolerated.

## How to Contribute

You can contribute by:
- Reporting bugs and technical issues.
- Suggesting new features or improvements.
- Improving the documentation.
- Translating UI strings or documentation.
- Submitting code changes and bug fixes.

## What Is Out of Scope

To keep the project maintainable, we do **not** accept:
- New third-party dependencies without a strong justification
- Complete rewrites of the styling or architecture
- Features that require a backend server or user accounts
- Changes that add ads, tracking, or telemetry
- Content that is not related to the Quran or its study

## Development Setup

### Requirements
- [Node.js](https://nodejs.org/) (for the local server)
- [Apache Cordova](https://cordova.apache.org/) (for Android builds)
- A modern browser (Chrome, Firefox, Safari, Edge)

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

The APK will be generated in `platforms/android/app/build/outputs/apk/`.

## Project Structure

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
└── ...
```

## Code Guidelines

- **JavaScript:** vanilla ES2020+, no frameworks
- **CSS:** follow the existing style; use CSS variables defined in `:root`
- **HTML:** semantic, accessible (ARIA labels, keyboard navigation)
- **No external dependencies** unless absolutely necessary
- **Comments:** explain *why*, not *what*
- **Indentation:** 2 spaces
- **Quotes:** double quotes for HTML, single quotes for JS
- Preserve offline functionality whenever possible.
- Respect the existing project structure.

## Commit Messages

We follow the [Conventional Commits](https://www.conventionalcommits.org/) convention:

```
<type>(<scope>): <short description>

[optional body]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`.

Examples:
```
feat(audio): add offline download for surahs
fix(reader): correct juz detection on page boundary
docs(readme): add installation instructions
```

## Submitting a Pull Request

Before opening a PR, please:
- [ ] Your branch is up to date with `main`
- [ ] The code runs without errors in a modern browser
- [ ] The changes respect the existing style and structure
- [ ] You have tested your changes on at least one platform (Web or Android)
- [ ] Your commit messages follow the convention above
- [ ] You have described what the PR changes and why

In the PR description, please include:
- A short summary of the change
- The motivation (issue number, bug, feature request…)
- Screenshots or a short recording if the change affects the UI

## Reporting Bugs

Before opening an issue, please:
1. Check if the bug has already been reported in the [issue tracker](https://github.com/zdig1/quranreader/issues).
2. Make sure you are running the latest release.

Then open a new issue with:
- A clear description of the problem.
- Steps to reproduce it.
- The affected application version and platform (Android / Web / iOS PWA).
- Screenshots, if relevant.

## Reporting Security Issues

**Do not report security vulnerabilities through public GitHub issues.**  
Please follow the process described in [SECURITY.md](SECURITY.md).

## Licensing

By contributing to this project, you agree that your contributions will be licensed under the **GNU General Public License v3.0 (GPL-3.0)** — the same license as the project.

See [LICENSE](LICENSE) for the full text.

## Recognition

Every contributor is credited in the release notes.  
If you prefer to remain anonymous, just let us know in your PR or issue.

Thank you for contributing to Quran Reader. 🍉
