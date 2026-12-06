# Changelog

## 20261206.0

First published release.

- Read-only WDX content plugin for 32-bit and 64-bit Total Commander.
- Archive metadata through libarchive: format, compression, entry counts,
  sizes, dates, encryption, Guess column and entry list.
- ZPAQ support with version-history columns.
- INI-configurable pattern rules and in-memory text extraction (JAR manifest
  keys and lists, Java properties, regex, entry aggregates).
- Built-in JAR/OSGi columns.
- Per-file result cache keyed by path, modification time and size.
- Universal `pluginst.inf` package plus `scripts\install.ps1` with
  stage/vcpkg/download dependency sources and `-Update`.
