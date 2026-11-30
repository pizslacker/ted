# Contributing to `ted`

Thank you for your interest in contributing to `ted`! `ted` is built to stay small, fast, portable across POSIX/Linux terminals, and free of external runtime dependencies.

## Design Principles

1. **Zero External Dependencies:** Core builds must rely exclusively on the C99 standard library and POSIX.1-2008 headers (`termios.h`, `unistd.h`, `sys/ioctl.h`, `sys/stat.h`, `signal.h`). Do not introduce `ncurses` or third-party libraries.
2. **Strict Compiler Hygiene:** All code must compile cleanly with zero warnings under:
   ```sh
   make CFLAGS="-std=c99 -O2 -Wall -Wextra -Werror -pedantic"
   ```
3. **Memory & Undefined Behavior Safety:** Every change touching buffer manipulation, undo/redo history, syntax scanning, or file I/O must pass both the standard test suite and the sanitizer suite:
```bash
   make check
make sanitize
```
4. **Keep Documentation Synchronized**: Any new CLI flag, keybinding, or `~/.tedrc` configuration option must be documented in `ted.1`, `README.md`, and `examples/tedrc`.

### Project Layout

- `src/ted.h` — Shared data structures (`erow`, `editOp`, `editorConfig`), enums, and module prototypes.

- `src/main.c` — CLI option parsing (`+LINE`, `-c/--config`, `-h/--help`, `-v/--version`), file validation, and main loop.

- `src/terminal.c` — Raw `termios` setup/teardown, XTerm SGR mouse & escape sequence decoding, and `SIGWINCH` handling.

- `src/syntax.c` — `HLDB` language definitions, syntax scanner, shebang detection, and matching-bracket finder.

- `src/buffer.c` — Row storage, tab expansion, selection bounds, range extract/delete/insert, and atomic undo/redo.

- `src/edit.c` — High-level editing commands, clipboard operations, incremental search, go-to-line, and key dispatch.

- `src/fileio.c` — File loading, crash-safe atomic saving (`mkstemp` + `fsync` + `rename`), and `~/.tedrc` parser.

- `src/render.c` — Screen append buffer (`abuf`), line-number gutter, viewport scrolling, and status/message bars.

- `tests/test_ted.c` — Headless unit test suite linked against `buffer.o`, `syntax.o`, `edit.o`, and `fileio.o`.

### Submitting a Pull Request

1. Fork the repository and create a focused branch from `main` (e.g., `fix/null-byte-search` or `feat/search-replace`).

2. Add unit tests in `tests/test_ted.c` covering new logic or regression fixes.

3. Run `make check`, `make sanitize`, and `man --warnings -E UTF-8 -l ted.1 > /dev/null`.

4. Open a pull request with a concise bulleted summary of your changes.

### Reporting Issues

When reporting a bug, please include:
- Your OS, terminal emulator, and compiler version (`gcc --version` or `clang --version`).
- Steps or a minimal binary sample to reproduce the issue.
- Output from a `make sanitize` build if reporting a crash or memory issue.

### License

By contributing to hexED, you agree that your contributions will be licensed under the GNU General Public License v3.0 (GPLv3).
