<p>
  <img src="https://raw.githubusercontent.com/JahidGittu/Git-Multiverse/main/assets/brand/logo-512.png" alt="GitMultiverse Logo" width="56" height="56" />
</p>

# GitMultiverse Homebrew Tap (`macOS & Linux`)

Official [Homebrew](https://brew.sh/) tap for **[GitMultiverse](https://github.com/JahidGittu/Git-Multiverse)** (`gitm` CLI, `gitmultiverse-server`, and `git-interceptor`), updated automatically on each release with SHA-256 verification.

[![Release](https://img.shields.io/github/v/release/JahidGittu/Git-Multiverse?display_name=tag&sort=semver)](https://github.com/JahidGittu/Git-Multiverse/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg)](https://github.com/JahidGittu/Git-Multiverse/blob/main/LICENSE)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20(arm64%20%7C%20x64)%20%7C%20Linux%20(amd64%20%7C%20arm64)-475569)](https://github.com/JahidGittu/Git-Multiverse/releases/latest)

---

## Video Walkthrough (Bangla)

https://github.com/user-attachments/assets/d8a22ead-249c-47b3-afdb-d86ba8c29442

> **Full HD (1080p):** [Download / Watch `GitMultiverse-Demo-BN-1080p.mp4`](https://github.com/JahidGittu/Git-Multiverse/releases/download/v3.0.0/GitMultiverse-Demo-BN-1080p.mp4) · বাংলা প্রোডাক্ট ওভারভিউ; বিস্তারিত ফিচার স্ট্যাটাস ও সিকিউরিটি সীমারেখার জন্য মূল [GitMultiverse README](https://github.com/JahidGittu/Git-Multiverse#feature-status-v300) দেখুন।

---

## Install via Homebrew

```bash
brew tap JahidGittu/tap
brew install gitmultiverse
```

Or in a single command:

```bash
brew install JahidGittu/tap/gitmultiverse
```

Verify installation:

```bash
gitm version
gitm doctor
```

Upgrade later:

```bash
brew upgrade gitmultiverse
```

### Supported Targets & Installed Binaries (`gitmultiverse.rb`)

- **Platforms:** macOS (`arm64` Apple Silicon & `x86_64` Intel) and Linux (`amd64` & `arm64`)
- **Binaries:** `gitm` (main CLI), `gitmultiverse-server` (local API server), `git-interceptor` (opt-in experimental `PATH` wrapper)

Looking for the **Desktop Workbench GUI** (`GitMultiverse-Desktop-macOS-*.tar.gz` / `Linux-amd64-*.tar.gz`) or `.deb` / `.rpm` / `.apk`? Download from [GitHub Releases](https://github.com/JahidGittu/Git-Multiverse/releases/latest).
