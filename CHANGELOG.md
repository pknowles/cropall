# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.10] - 2026-12-07

### Security

- Bumped Pillow 12.3.0 -> 13.0.0, fixing GHSA-xvh5-g6gv-559v
  (CVE-2026-112902, memory disclosure and segfault in the libtiff encoder
  via crafted TIFF tags) and GHSA-xcvg-w56q-r89m (CVE-2026-128067, heap
  buffer overflow saving TIFF with libtiff when tags override image size).

### Added

- GitHub Actions workflow to build Linux and Windows release packages with
  PyInstaller and attach them to GitHub Releases automatically on tag push.

## [0.9] - 2024-01-08

### Added

- Standalone PyInstaller packaging for Linux and Windows releases.
- Persistent configuration (`cropall.ini`) replacing command line arguments.
- "About" popup listing controls.
- Options menu with checkboxes, including a toggle for crop guides.
- Dropdown to choose the region selection mode, plus click-drag selection.
- DPI-aware initial window size.

### Changed

- Migrated to Python 3.
- Replaced the `convert` subprocess call with the `wand` ImageMagick
  bindings.
- Split `cropall.py` into separate modules (`gui.py`, `box.py`,
  `cropper.py`, `error_handler.py`).
- Switched to the breeze `ttkthemes` theme.
- Windows builds no longer show a console window.
- Ask before overwriting existing files by default.

### Fixed

- Disallowed crops with zero area.
- Aspect ratio division-by-zero and several selection/resizing bugs when
  holding shift or dragging past the image boundary.
- Grid layout hiding controls; image/preview panes swapped.
- File dialog no longer opens behind the main window.

## [0.1] - 2016-02-14

### Added

- Initial release: a minimal Tkinter GUI wrapping ImageMagick's `convert`
  for quickly previewing and batch-cropping images.
