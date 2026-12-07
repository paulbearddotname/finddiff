# Find Diff

`finddiff` compares two directory trees and prints the records that differ.

Each record is a line of tab-separated fields: `-` for directory A or `+` for directory B, then the mode, user, group, modification time, size and path.
A file in both trees that differs is printed twice, once with `-` and once with `+`.

![finddiff: compare two directory trees, and print one record for each file that differs](finddiff.svg)

## Website

https://paulbeard.name

## Requirements

- bash 3.2 or later
- Optionally, `perl` or GNU `find` (`gfind`), for faster file listing
- Optionally, `column`, for `-c`

## Install

Install the tool, and its man page:

```bash
sudo make install
```

Then `man finddiff` shows the manual.
To install somewhere other than `/usr/local`, set `PREFIX`: `make install PREFIX="${HOME:?}/.local"`.
To remove the tool and its man page, run `sudo make uninstall`.

## Help

```text
$ finddiff -h
finddiff version 1.1.0
Copyright (c) 2026 Paul Beard.
Website: paulbeard.name

finddiff compares two directory trees and prints the records that differ.

Usage: finddiff [-h] [-c] DIR_A DIR_B

Options:
 -h    show this help
 -c    align the output in columns
 DIR_A directory A
 DIR_B directory B
```

## Limitations

- Only regular files are printed. Changes to directories and symbolic links are not.
- File names that contain a tab or a newline are not supported.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Security

See [SECURITY.md](SECURITY.md) to report a security problem.

## Test

```bash
./test
```

The tests run `./lint` and then the tests on this machine, and again in a Debian container when Podman, Docker or the macOS `container` tool is running.

## Licence

BSD 2-Clause licence. See [LICENSE](LICENSE).
