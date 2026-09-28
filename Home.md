# ZArchiveSharp Documentation

Welcome to the ZArchiveSharp documentation. This guide covers everything you need to know about using ZArchiveSharp for archive creation, zstd compression, and batch processing.

## Table of Contents

### Getting Started
- **[[Getting-Started|Getting Started]]** — Installation, prerequisites, and your first archive
- **[[CLI-Reference|CLI Reference]]** — Command-line tool usage and options

### Core Concepts
- **[[ZAR-Format|ZAR Format]]** — Archive format specification, structure, and design decisions
- **[[Zstd-Compression|Zstd Compression]]** — Compression levels, strategies, and tuning guide
- **[[Seekable-Format|Seekable Format]]** — Seekable zstd framing (Foot + Head tables)

### API Documentation
- **[[API-Reference|API Reference]]** — Complete library API for all public types and methods
- **[[Pipeline|Pipeline]]** — Batch operations, progress reporting, and collision handling

### Advanced Topics
- **[[Benchmarks|Benchmarks]]** — Performance characteristics and optimization tips
- **[[FAQ|FAQ]]** — Frequently asked questions and troubleshooting

### Releases
- **[Release Notes](https://github.com/purelogiccode/ZArchiveSharp/blob/master/docs/release-notes.md)** — Version history, v1.4.0 highlights, and upgrade notes
- **[What's New in v1.4.0](https://github.com/purelogiccode/ZArchiveSharp/blob/master/WhatsNew.md)** — Full notes for the current release

---

## Overview

ZArchiveSharp is a pure-C# port of the [ZArchive 0.1.2](https://github.com/Exzap/ZArchive) library. It provides:

1. **Archive format** — Directory-tree archives with per-block zstd compression (64 KiB blocks)
2. **zstd codec** — Complete RFC 8878 encoder and decoder (levels 1–22, all 9 strategies)
3. **Seekable format** — zeekstd-compatible seekable zstd framing
4. **Pipeline** — Batch pack/extract with progress, pause, cancellation, and collision policies
5. **CLI tool** — `zar` command matching `zarchive.exe` behavior

### Key Properties

| Property | Value |
|----------|-------|
| **Target frameworks** | `net8.0`, `net9.0`, `net10.0` |
| **Runtime dependencies** | None (BCL only) |
| **Unsafe code** | None in the zstd path |
| **Trimmable** | Yes |
| **AOT compatible** | Yes |
| **License** | MIT |

### Byte-Identity Guarantee

ZArchiveSharp produces **byte-identical output** to:
- The original C++ `zarchive.exe` (ZArchive 0.1.2)
- libzstd 1.5.7 (frozen reference)
- zeekstd (seekable format)

This is verified by 4292 library tests plus 43 CLI battle tests, including parity validation against native tools.

---

## Quick Links

| Topic | Description |
|-------|-------------|
| [Installation](https://github.com/purelogiccode/ZArchiveSharp/wiki/Getting-Started#installation) | How to install ZArchiveSharp |
| [Pack a Directory](https://github.com/purelogiccode/ZArchiveSharp/wiki/Getting-Started#packing-a-directory) | Create your first archive |
| [Extract an Archive](https://github.com/purelogiccode/ZArchiveSharp/wiki/Getting-Started#extracting-an-archive) | Extract archive contents |
| [CLI Usage](https://github.com/purelogiccode/ZArchiveSharp/wiki/CLI-Reference#usage) | Command-line tool reference |
| [Compression Levels](https://github.com/purelogiccode/ZArchiveSharp/wiki/Zstd-Compression#compression-levels) | Choosing the right level |
| [Pipeline API](https://github.com/purelogiccode/ZArchiveSharp/wiki/Pipeline#basic-usage) | Batch operations |
| [Error Handling](https://github.com/purelogiccode/ZArchiveSharp/wiki/API-Reference#error-handling) | Exception types and handling |
