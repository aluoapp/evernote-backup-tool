# Evernote Backup Tool (Official Desktop Releases & Issue Tracker)

> **Important Note on Repository Scope:**  
> This repository hosts **official installers/checksums, public changelogs, compatibility notes, and issue tracking** for the commercial desktop application **[Evernote Backup Tool](https://evernote-backup.aluo.app/)** by `aluo.app` (macOS & Windows). It does **not** host the commercial desktop application source code.  
>  
> Looking for the open-source Python CLI? Visit [`vzhd1701/evernote-backup`](https://github.com/vzhd1701/evernote-backup) (MIT) — or our MIT-licensed `.enex` auditor [`aluoapp/enex-audit`](https://github.com/aluoapp/enex-audit).

[![Latest Release](https://img.shields.io/github/v/release/aluoapp/evernote-backup-tool?label=latest%20release)](https://github.com/aluoapp/evernote-backup-tool/releases/latest)
[![Platform](https://img.shields.io/badge/platform-macOS%20(arm64%20%7C%20x64)%20%7C%20Windows%20x64-slate)](https://evernote-backup.aluo.app/download/)
[![Website](https://img.shields.io/badge/website-evernote--backup.aluo.app-22c55e)](https://evernote-backup.aluo.app/)

> [简体中文说明](README.zh-CN.md) · [日本語](README.ja.md) · [Official Website](https://evernote-backup.aluo.app/) · [Changelog](CHANGELOG.md)

---

## Overview

**Evernote Backup Tool** is a native-packaged desktop application for **macOS** and **Windows** that downloads your entire **Evernote International** or **Yinxiang (印象笔记)** account into a local SQLite database, produces a local verification report, and exports notes with all attachments to:

- **`.enex` (Evernote XML)** — lossless notebook or single-note archives for UpNote, Apple Notes, Joplin, or long-term storage.
- **Offline Searchable HTML** — browsable local web archive with index page, tag filtering, and relative attachment links.
- **Obsidian-Ready Markdown** — stack/notebook folder hierarchy, YAML frontmatter (`title`, dates, `tags`, `notebook`, `guid`, `source`, `stack`), and local resource folders.

Everything runs locally on your machine. Notes and attachments are never uploaded to any conversion server.

---

## Open-Source CLI vs. Desktop GUI: Which One Should You Use?

| Criteria | `vzhd1701/evernote-backup` (Open-Source CLI) | `Evernote Backup Tool` (Desktop GUI) |
| :--- | :--- | :--- |
| **Interface** | Terminal (`init-db`, `sync`, `export`) | Visual Mac & Windows desktop app + system tray |
| **Supported OS** | macOS, Windows, Linux, Docker | macOS (Apple Silicon & Intel), Windows (x64) |
| **Export Formats** | `.enex` only | **`.enex` + Searchable Offline HTML + Markdown** |
| **Local Verification** | CLI output & `manage check` | Built-in visual local verification report (notes, attachments, failures) |
| **Scheduled Backups** | External cron / scripts | Built-in scheduler (interval/daily) + incremental overwrite |
| **Yinxiang (印象笔记)** | Via `--backend china` flag | Built-in visual account selector |
| **Pricing** | Free & Open Source (MIT) | Free full sync & verification + 50-note export trial; one-time note packs ($29 / $49 / $79) |

Detailed comparison: [evernote-backup CLI vs. GUI Guide](https://evernote-backup.aluo.app/blog/evernote-backup-cli-gui-alternative/)

---

## Download & Verify Checksums (v3.0.0)

Official installers can be downloaded from [evernote-backup.aluo.app/download/](https://evernote-backup.aluo.app/download/) or the [GitHub Releases](https://github.com/aluoapp/evernote-backup-tool/releases/latest) page:

| Platform | Architecture | Package | Download | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **macOS** | Apple Silicon (M1–M4) | `.dmg` | [`Evernote-Backup-Tool-3.0.0-macOS-arm64.dmg`](https://download.evernote-backup.aluo.app/download/Evernote-Backup-Tool-3.0.0-macOS-arm64.dmg) | `269cbccc9f162422e646c44259daea7376d80ad459f6479bc3921b3e0f54eac9` |
| **macOS** | Intel (`x86_64`) | `.dmg` | [`Evernote-Backup-Tool-3.0.0-macOS-x86_64.dmg`](https://download.evernote-backup.aluo.app/download/Evernote-Backup-Tool-3.0.0-macOS-x86_64.dmg) | `336cfba0c931d34f4827677b6fafe5f369f7ee4137a32875ca329c967a23abb7` |
| **Windows** | 64-bit (`x64`) | `.zip` (Portable) | [`evernote-backup-gui-3.0.0.zip`](https://download.evernote-backup.aluo.app/download/evernote-backup-gui-3.0.0.zip) | `57a5731fcf3dc0c5360ecacbf8a101e59f9736c213822bfe0f8a0bc150ec6e46` |

### Install via Homebrew (macOS)

```bash
brew tap aluoapp/tap
brew install --cask evernote-backup-tool
```

### Verify SHA-256

Compare your downloaded installer against [`SHA256SUMS.txt`](SHA256SUMS.txt) or the file attached to each [GitHub Release](https://github.com/aluoapp/evernote-backup-tool/releases/latest):

```bash
# macOS
shasum -a 256 Evernote-Backup-Tool-3.0.0-macOS-arm64.dmg

# Windows (PowerShell)
Get-FileHash .\evernote-backup-gui-3.0.0.zip -Algorithm SHA256
```

---

## Trial & Licensing Summary

- **Free Trial ($0, no card required):** Sync your full account locally, inspect the local verification report, and export **50 unique notes** (with all referenced attachments) across ENEX, HTML, and Markdown.
- **One-Time Note Packs (No Subscription):**
  - **$29** — Up to 1,000 unique exported notes
  - **$49** — Up to 10,000 unique exported notes
  - **$79** — Up to 50,000 unique exported notes
- Packs stack and never expire. Re-exporting the same note or switching formats does not consume additional note quota. Existing legacy unlimited Backup/Migration keys retain their original entitlements.

---

## Free Companion Tools (Browser & CLI)

- **Browser-Local ENEX Toolkit (8 free tools, zero uploads):** [evernote-backup.aluo.app/tools/](https://evernote-backup.aluo.app/tools/)
- **Open-Source CLI Auditor (`enex-audit`, MIT):** [github.com/aluoapp/enex-audit](https://github.com/aluoapp/enex-audit)
- **Migration Knowledge Base:** [github.com/aluoapp/awesome-evernote-migration](https://github.com/aluoapp/awesome-evernote-migration)

---

## Troubleshooting & Support

- **macOS SSL certificate errors:** See [Fix Evernote SSL Certificate Verify Failed on macOS](https://evernote-backup.aluo.app/blog/fix-evernote-ssl-certificate-verify-failed-macos/) (v3.0.0 also includes improved system CA fallback).
- **Bug reports & export compatibility issues:** [Open a GitHub Issue](https://github.com/aluoapp/evernote-backup-tool/issues/new/choose).
- **License keys, billing, or private account support:** Email **`support@aluo.app`** (do **not** post license keys, receipts, or personal notes in public GitHub issues).
