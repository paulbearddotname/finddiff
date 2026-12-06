# finddiff Specification

This document specifies what `finddiff` does, and the qualities its design relies on.
It describes behaviour, not how any particular version is written.

## Purpose

`finddiff` compares two directory trees by their metadata and prints the regular files that were added, removed or changed between them.
It never reads file content.

## Terms

- **Tree A**, **tree B**: the two directories compared, `DIR_A` and `DIR_B`.
  A is the "before" side and B the "after" side.
- **Entry**: a regular file, directory or symbolic link found under a tree.
- **Relative path**: an entry's path with its tree's root removed, starting with `/`.
  `DIR_A/x/y` and `DIR_B/x/y` both have the relative path `/x/y`.
- **Attributes**: an entry's type, permission bits (including set-user-ID, set-group-ID and sticky), owner, group, modification time in whole seconds, and size.

## Invocation

| Option | Effect |
| --- | --- |
| `-h` | Print the usage text to standard error and exit successfully. |
| `-c` | Align the output in columns instead of separating fields with tabs. |
| `DIR_A` | The "before" directory. |
| `DIR_B` | The "after" directory. |

A `DIR_A` or `DIR_B` starting with `-` is treated as a relative path, not as an option.

## Validation

Each failure prints a message to standard error and exits with a non-zero status.

| Condition | Message |
| --- | --- |
| Unknown option, wrong number of arguments, or empty argument | the usage text |
| `DIR_A` missing or not a directory | `DIR_A is not a directory` |
| `DIR_B` missing or not a directory | `DIR_B is not a directory` |

## Behaviour

### Listing

Each tree is listed recursively, producing one record per entry with its attributes and relative path.

- Symbolic links are listed, not followed.
- Other types, such as named pipes, sockets and device files, are left out.
- Repeated slashes in paths are collapsed.
- Entries that can't be read are reported to standard error, and the listing continues.

### Joining

Both listings are sorted by relative path, using the same ordering, and then merged in a single pass as a full outer join on relative path.
Each output row pairs the attributes in A with the attributes in B for one path, and either side may be absent.

### Comparison

For each row, in path order:

| In B | In A | Output |
| --- | --- | --- |
| regular file | regular file, same attributes | nothing |
| regular file | regular file, different attributes | `-` record for A, then `+` record for B |
| regular file | anything else, or absent | `+` record for B |
| anything else, or absent | regular file | `-` record for A |
| anything else, or absent | anything else, or absent | nothing |

Two regular files are the same if their permission bits, owner, group, modification time and size are all equal.
Content is not compared.

### Output

Records go to standard output, one per line, ordered by relative path, with `-` before `+` for the same path:

```text
SIGN	MODE	UID	GID	MTIME	SIZE	PATH
```

- `SIGN`: `-` for tree A, `+` for tree B.
- `MODE`: four-digit octal permission bits.
- `UID`, `GID`: numeric owner and group.
- `MTIME`: modification time in seconds since the epoch.
- `SIZE`: size in bytes.
- `PATH`: the relative path.

With `-c`, the same fields are padded with spaces into aligned columns, and the output is no longer tab-separated.

Identical trees produce no output.

### Exit status

- Zero when the comparison completed without errors, whether or not differences were found.
- Non-zero when validation failed, or when any stage of the comparison failed, such as an unreadable directory.
  The records that could be produced are still printed.

## Non-functional requirements

### Streaming

- Work flows through a chain of concurrent stages: list, normalise, sort, join, compare, format.
  Each stage consumes the previous stage's output as a stream of records, one per line.
- Apart from sorting, and aligning columns with `-c`, no stage holds a full listing in memory.
  The sort may spill to temporary storage for large trees.
- Sorting is the only stage that must see all of its input before producing output.
  The two trees are listed concurrently.

### Joining instead of lookups

- The comparison is a merge of two sorted streams, not a lookup per entry.
  The cost is dominated by the two sorts, `O(n log n)`, followed by one linear pass.
- Both listings must use the same sort order, and paths must be normalised the same way, or matching entries are missed and reported as one removed and one added.

### Performance

- Each entry costs one metadata read and no content reads.
- Faster listing strategies are used when the system offers them, with slower, portable fallbacks that produce identical output.

### Portability

- Runs on Linux and macOS, and other Unix-like systems with equivalent tools.
- The output is the same whichever listing strategy is used.

### Side effects

- Neither tree is modified.
- Nothing is written apart from standard output and standard error.

## Limitations

- Only regular files are reported.
  Added, removed or changed directories and symbolic links are not, except where they replace a regular file.
- Paths that contain a tab or a newline are not supported, because those characters separate fields and records.
- A file whose content changes while all its attributes stay the same is treated as unchanged.
- A device number is not compared, so the same file on different filesystems compares equal.
