# Changelog

All notable changes to Pasted. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). The section for a version is what
the update window and the GitHub release show.

## [Unreleased]

## [0.3.5] - 2026-11-28

### Added

- Removing tracking parameters also cleans Amazon links: referral tags
  (also the `/ref=...` part of the path), affiliate tags, and search
  details on product pages. Amazon search result pages keep their
  parameters.

### Changed

- Updated the bundled SQLite (with SQLCipher) and other libraries for
  security fixes; existing history, encrypted or not, opens as before.

## [0.3.4] - 2026-11-01

### Fixed

- "Remove tracking parameters from links" now also works for a plain
  Cmd-V in any app, not only when pasting from the shelf: a copied link
  is put back on the clipboard without its tracking parameters.
- Notes in Settings are no longer cut off after three lines.

## [0.3.3] - 2026-10-15

### Added

- Cards for copied files show a preview of the content: a frame of a
  video, the first page of a PDF or document. Previews are made on your
  Mac with Quick Look and kept even after the file is deleted.

### Fixed

- Screenshots and images copied together with their file (CleanShot,
  browsers and others) show as images instead of a file icon.
  Existing items are updated on first launch.
- Files copied in Finder as file references show their real name and path.

### Changed

- The update window shows what changed in the new version, taken from this
  changelog, instead of only a link to the release notes.

## [0.3.2] - 2026-10-12

### Added

- An option to refuse pinning sensitive items: Settings > Privacy, "Don't
  allow pinning kept items" (off by default). Pinning keeps an item for
  good, so with this on a kept password or code always disappears at its
  deadline. `pasted pin` respects it too; items pinned before stay.

## [0.3.1] - 2026-10-12

### Fixed

- The hint in the shelf's search field is readable again: it is darker in
  light mode, brighter in dark mode, and the field no longer lets dark
  windows behind the shelf show through.

## [0.3.0] - 2026-10-12

### Added

- Pasted updates itself: Check for Updates… in the menu bar icon's menu,
  and automatic checks in Settings > General. Updates are only offered
  once a release is marked as a regular release.
- Smart pinboards: save a search (Cmd-S in the shelf) as a tab that always
  shows what in history matches it, such as `type:link app:slack`.
- Jump from a search result to its place in history or its pinboard
  (Cmd-G, or Show in Clipboard on the card's menu).
- Clear just the last 15 minutes, hour or 24 hours of history.
- A `device:` search filter, for example `device:macbook`.

### Changed

- Releases are signed with a Developer ID and notarized by Apple, so
  Pasted opens like any other app.
- The bundle identifier is now `io.github.houseofmackee.pasted`. Coming
  from 0.2.x, macOS asks for Accessibility permission once more; an
  encryption key moves to the new Keychain item by itself.
- Faster search on large histories (every search under 10 ms at 100,000
  items).

## [0.2.2] - 2026-10-11

### Fixed

- The "close matches" checkbox in Settings > General is no longer cut off.

### Changed

- Releases are built and published by GitHub Actions.
- Updated the encryption and other libraries; encrypted history stays
  readable.

## [0.2.1] - 2026-10-10

### Changed

- Releases are signed with a stable certificate, so the Accessibility
  permission carries over to new versions.

## [0.2.0] - 2026-10-10

### Added

- Click sounds when copying and pasting, also for your own Cmd-V.
- Click the menu bar icon to open the shelf; right-click it for the menu.
- The shelf's search field and tabs can be left aligned, centered or right
  aligned.

## [0.1.0] - 2026-10-10

First release: clipboard history on a visual shelf, pinboards, fast search
with filters and close matches, text in images (OCR), link previews, rich
text, Paste As cleanups, snippet placeholders, rules, a Paste Stack,
statistics, export and backups, optional encryption at rest, a read-only
MCP server for AI tools, VoiceOver support, and importing from Paste.

[Unreleased]: https://github.com/houseofmackee/pasted/compare/v0.3.5...HEAD
[0.3.5]: https://github.com/houseofmackee/pasted/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/houseofmackee/pasted/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/houseofmackee/pasted/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/houseofmackee/pasted/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/houseofmackee/pasted/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/houseofmackee/pasted/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/houseofmackee/pasted/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/houseofmackee/pasted/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/houseofmackee/pasted/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/houseofmackee/pasted/releases/tag/v0.1.0
