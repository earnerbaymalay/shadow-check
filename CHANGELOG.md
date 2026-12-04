# Changelog

All notable changes to **Shadow Check** are documented in this file.

## [1.0.0] - 2026-12-04

### Added
- **Passive BLE & Wi-Fi fingerprinting (`shadowcheck/`):** Cross-session device fingerprinting using public/static addresses, BLE advertisement traits, and optional 802.11 probe-request IE layouts without capturing message content or personal identifiers.
- **Recurrence & tracker engine (`shadowcheck/engine.py`):** Scores devices seen across 2+ places or days by proximity (RSSI) and fingerprint strength; flags Apple Find My, Tile, Samsung SmartTag, and Chipolo trackers.
- **Local web dashboard (`shadowcheck/dashboard.py`, `dashboard.html`):** Loopback-by-default HTTP UI with strict CSP nonces, per-run CSRF tokens, live alert feed, device table, allowlisting, per-device encounter timeline SVG, and optional LAN/VPN Basic Auth mode.
- **Living HTML report (`shadowcheck/report.py`):** Self-contained, auto-refreshing desktop report rewritten on each scan tick (`~/Desktop/Shadow Check Report.html`).
- **Remote ingest & Android sensor app (`shadowcheck/ingest.py`, `android/`):** Authenticated `/api/ingest` endpoint and native Kotlin Android app (BLE + Wi-Fi AP scanning, screen-off tracker filters, offline queue, alert notifications).
- **CI, security & portability (`scripts/prereqs.mjs`, `.github/workflows/`):** Reusable security/lint/test gates (`ruff check .`, `pytest`, Gitleaks) alongside Python 3.10/3.12 test matrix and Apache-2.0 licensing (`LICENSE`, `NOTICE`).
- **Documentation (`README.md`, `docs/dashboard-preview.svg`):** Added dashboard preview SVG and Android emulator test documentation (`docs/ANDROID.md`, `docs/EMULATOR_TEST.md`).

### Fixed
- Resolved Ruff lint warnings (`BLE001`, `PLW1510`, `SIM115`, `UP031`, `UP041`, `ISC004`) across core modules and tests.
- Guarded `/proc` scanner process lookup and POSIX file-mode test assertion for cross-platform test execution on Windows and Linux.
- Configured `pythonpath = ["."]` in `pyproject.toml` so `pytest` executes cleanly without requiring an editable install first.
