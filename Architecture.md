## 🏗️ Arsitektur Modular (v4.0.0)

```
music-mix-playlist-downloader/
├── downloader.py              # Thin entry point (142 baris)
├── pyproject.toml             # PEP 621 packaging
├── mmpd/                      # Package modular (20 modul)
│   ├── config.py              # Path & env detection (Termux/Linux/Windows)
│   ├── logger.py              # Structured logging + rotation
│   ├── cache.py               # SQLite cache (translation + lyrics)
│   ├── types.py               # TrackInfo, LyricsResult, LyricsProvider Protocol
│   ├── ui.py                  # Banner, theme, questionary helpers
│   ├── ytdlp.py               # yt-dlp wrapper (opts builder, hooks)
│   ├── lyrics.py              # Transliteration + translation pipeline
│   ├── lyrics_providers.py    # LRCLIB + syncedlyrics + fallback chain
│   ├── spotify.py             # Spotify URL parser (spotipy)
│   ├── spotify_client.py      # SpotifyClient (official API)
│   ├── isrc_matcher.py        # ISRC-based YouTube matching (99%+ accuracy)
│   ├── concurrent.py          # ThreadPoolExecutor wrapper
│   ├── doctor.py              # mmpd doctor diagnostics
│   ├── utils/                 # Stateless utilities
│   │   ├── ffmpeg.py          # FFmpeg subprocess wrapper (no shell injection)
│   │   ├── fs.py              # Atomic write, file ops
│   │   └── matching.py        # rapidfuzz wrapper, query cleaning
│   └── modes/                 # Mode handlers (CLI menus)
│       ├── download.py        # Mode 1/4/5 (YouTube/Spotify/SoundCloud)
│       ├── retrofit.py        # Mode 2 (Perbaiki file lama)
│       └── organizer.py       # Mode 3 (Auto-organizer)
├── tests/                     # 376 unit tests, 79% coverage
├── .github/workflows/ci.yml   # GitHub Actions CI/CD (Python 3.9-3.14)
├── .pre-commit-config.yaml    # Pre-commit hooks (ruff + black + mypy)
├── CONTRIBUTING.md            # Guide untuk kontributor
└── docs/CHANGELOG.md          # Changelog v3.0 → v4.0
```

---

## 🧪 Testing & Quality Assurance

```bash
# Run semua test
pytest tests/ -v

# Run dengan coverage report
pytest tests/ --cov=mmpd --cov-report=term

# Generate HTML coverage report
pytest tests/ --cov=mmpd --cov-report=html
# Buka: htmlcov/index.html
```

- **376 unit tests**, 0 failures
- **Coverage 79%** (target: 78%)
- **CI/CD**: GitHub Actions auto-run di Python 3.9-3.14 (Linux + macOS)
- **Pre-commit hooks**: ruff + black + mypy auto-run sebelum commit

Lihat [`tests/README.md`](tests/README.md) untuk dokumentasi lengkap test suite.

---

## 🤝 Kontribusi

Lihat [`CONTRIBUTING.md`](CONTRIBUTING.md) untuk guide lengkap cara berkontribusi:
- Setup environment
- Testing workflow
- Code style (ruff + black + mypy)
- PR process

---

## 📋 Changelog

Lihat [`docs/CHANGELOG.md`](docs/CHANGELOG.md) untuk riwayat lengkap v3.0 → v4.0.

### Versi Singkat:

| Version | Highlight |
|---|---|
| **4.0.0** | Production ready — hapus legacy, 376 tests, 79% coverage, pre-commit |
| 3.5.0 | SQLite cache (translation + lyrics), 333 tests, 77% coverage |
| 3.4.0 | 234 unit tests + GitHub Actions CI/CD + bug fix transliteration |
| 3.3.0 | Spotify official API (spotipy) + ISRC matching + concurrent downloads |
| 3.2.0 | Module extraction: downloader.py 1165→142 baris (-88%) |
| 3.1.0 | Package mmpd/ + pyproject.toml + LRCLIB + doctor + logging |
| 3.0.0 | Initial release (Fase 1: critical fixes + security) |

---

## 📄 License

MIT License — bebas pakai, modifikasi, dan distribusi.

---

## 🙏 Credits

**Artfully Crafted by ✦ NanoMindExplorer ✦**

Powered by:
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — YouTube/SoundCloud downloader
- [spotipy](https://spotipy.readthedocs.io/) — Spotify Web API
- [LRCLIB](https://lrclib.net/) — Synced lyrics database (gratis, no-auth)
- [syncedlyrics](https://github.com/moehmeni/syncedlyrics) — Multi-source lyrics aggregator
- [rich](https://rich.readthedocs.io/) — Terminal UI (Cyberpunk theme)
- [FFmpeg](https://ffmpeg.org/) — Audio conversion + cover art injection