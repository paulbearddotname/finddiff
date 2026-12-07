# Changelog

All notable changes to finddiff are listed here, newest first.

## Unreleased

## 1.3.0 - 2026-12-07

### Changed

- File listing works with BusyBox `find` and `stat`, and with GNU `stat` without GNU `find`, so `finddiff` runs on Alpine without the `findutils` package.
- `-c` without a working `column` stops at once with `column not found`. It used to compare the trees first, then fail with `column: command not found`.

### Fixed

- Without a supported `find` or `stat`, `finddiff` stops with `No supported find or stat found`. It used to try BSD `stat` anyway, and fail with its errors.

## 1.2.0 - 2026-12-07

### Added

- `make install` installs the tool and its man page, and `make uninstall` removes them. Set `PREFIX` to install somewhere other than `/usr/local`.
- A `finddiff.1` man page.

### Changed

- The `-h` description reads "finddiff compares two directory trees and prints the records that differ.", the same as the README.

## 1.1.0 - 2026-11-13

### Added

- `-c` aligns the output in columns.

### Changed

- The usage text shows the script's name, not its full path.
- A `DIR_A` or `DIR_B` that starts with `-` is accepted. It used to be rejected.

### Fixed

- A file given as `DIR_A` or `DIR_B` is now an error, `DIR_A is not a directory`. It used to print warnings and exit 0.

## 1.0.1 - 2026-11-09

### Changed

- The records are printed on stdout. They used to be printed on stderr.
- The usage text describes the tool.

### Fixed

- A `DIR_A` or `DIR_B` that starts with `-` is rejected, so it can't be read as an option.
- A failure in any stage of the comparison is now reported.

## 1.0.0 - 2026-04-26

### Added

- First release.
