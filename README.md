# Navigap map data

Finished map files for Navigap, an app for boating and fishing: land, depths, contour lines, and marks and lights.

**Not for navigation.** Use the official charts of your country.

| Here | What it is |
|---|---|
| [catalog.json](catalog.json) | The newest pack of each place, which the app reads |
| `packs/` | Each version of each place: files, checksums, and what they are made of |
| `raw/` | Each source: where it is from, version, checksum, licence and unit |
| [LICENSES.md](LICENSES.md) | The licence of each file, and the credits |

The files themselves are attached to the [releases](https://github.com/navigap/navigap-data/releases).

- `format` says how the files are built. The app only uses formats it can read.
- `version` is the day of the content and a number, such as 2026-12-31.1. A published version never changes. A correction is a new version.

## History
- **2026-12-31**: First pack, Sydney.
