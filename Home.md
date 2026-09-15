<p align="center"><img src="icon.png" alt="Frontend-Killer" width="140"></p>

# Frontend-Killer

> **Version**: v1.1-RC1 · A professional emulator game metadata management platform

Frontend-Killer is a web-based retro game metadata management tool that transforms ROM file collections into game list data ready for use by frontend launchers like Pegasus, ES-DE, RetroBat, and more.

![Frontend-Killer](image.png)

---

## Key Features

- 🕹️ **Multi-format Support** — Import/export for Pegasus, ES-DE, RetroBat, EmuELEC, Lakka, Skraper
- 📡 **Online Scraping** — Integrated ScreenScraper API with 50 media types and CRC32 matching
- 📁 **Batch Processing** — Batch import/export of game data and media files
- 🔄 **Platform Merging** — Merge multiple sub-platforms into unified management
- 🌐 **Multi-language Interface** — Chinese, English, and Japanese
- 🎨 **Media Management** — Auto-manage covers, screenshots, videos, bezels, and more
- ⚙️ **Flexible Configuration** — Custom rule templates for different frontend formats
- 💾 **Built-in Database** — H2 embedded database for easy data management

---

## Quick Navigation

| | | |
|---|---|---|
| 🚀 [Quick Start](Quick-Start) | 📥 [Data Import](Data-Import) | 📤 [Data Export](Export) |
| 🎮 [Game List](Game-List) | ✏️ [Game Edit](Game-Edit) | 🔀 [Platform Merge](Platform-Merge) |
| 🔍 [Scraper System](Scraper) | 🖼️ [Media Download](Media-Download) | ⚙️ [System Settings](System-Settings) |
| 📋 [Platform Management](Platform-Management) | 📊 [Task Management](Task-Management) | ❓ [FAQ](FAQ) |

---

## Advanced Documentation

| Topic | Description |
|-------|-------------|
| [Import Templates](Import-Templates) | Complete import template configuration reference (v2 & v3) |
| [Export Functionality](Export-Functionality) | Export rules, media mapping, and output configuration |
| [V3 Template System](V3-Templates) | Unified v3 template format with expression engine |
| [Media Mapping](Media-Mapping) | Media file path mapping between templates and database |
| [ScreenScraper Media Mapping](ScreenScraper-Media-Mapping) | ScreenScraper nomcourt to database field reference |

---

## Supported Frontend Formats

| Frontend | Import | Export |
|----------|--------|--------|
| Pegasus | `pegasus.json` / `pegasus-v3.json` | `pegasus.json` / `pegasus-v3.json` |
| ES-DE | `esde.json` / `esde-v3.json` | `esde.json` / `esde-v3.json` |
| RetroBat | `retrobat.json` / `retrobat-v3.json` | `retrobat.json` / `retrobat-v3.json` |
| EmuELEC | `emuelec.json` / `emuelec-v3.json` | `emuelec.json` |
| Lakka | `lakka.json` | `lakka.json` |
| Skraper (ES) | `skraper-es.json` / `skraper-es-v3.json` | — |

---

## Tech Stack

- **Backend**: Spring Boot 3.2.x + Java 17
- **Database**: H2 Embedded
- **Frontend**: Pure HTML + CSS + JavaScript
- **Scraping**: ScreenScraper API v2
- **Deployment**: Executable JAR / Docker / Windows EXE / unRAID (Community Applications)
