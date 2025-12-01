# cli-textcounter — Simple Text Count Tool in Go

A minimal, clean, and fully tested clone of the classic Unix `wc` utility, built as a portfolio project to demonstrate proficiency in Go.

This program counts **words** (default), **lines** (`-l`), or **bytes** (`-b`) from standard input — exactly like the real `wc`, but intentionally kept small and educational.

## Features

- Zero dependencies
- Reads from `stdin` (great for piping)
- Supports three modes:
  - Word count (default)
  - Line count (`-l`)
  - Byte count (`-b`)
- 100% test coverage for core logic
- Clean, idiomatic Go

## Quick Demo

```bash
$ cat lorem.txt | ./wordcounter-linux
26160
```

```bash
$ cat lorem.txt | ./wordcounter-linux -l
10028
```

```bash
$ cat lorem.txt | ./wordcounter-linux -b
178324
```

# Flags

| Flag  | Description |
| ----------- | ----------- |
| ```-l``` | Count lines |
| ```-b``` | Count bytes |
| (no flag) | Count words (default) |

# Tests

```bash
go test -v
```
