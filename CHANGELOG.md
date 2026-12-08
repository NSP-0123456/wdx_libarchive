# Changelog

## 20261208.0

- The plugin is now built against libarchive from the vcpkg tree at
  `C:\dev\devperso\vcpkg` (`installed\x64-windows` / `installed\x86-windows`)
  instead of a separate libarchive source build. The vcpkg build (3.8.9)
  needs six runtime DLLs — `archive.dll`, `libz`, `bz2`, `liblzma`, `lz4`,
  `zstd` — because its XML support uses the system `XmlLite.dll`; `libxml2.dll`
  and `iconv-2.dll` are no longer bundled.
- New `USER_GUIDE.md`: supported formats, every built-in column, custom-column
  recipes (Spring Boot audit, security triage, ISO/video, game mods, plugin
  package validation) and instructions for updating the external DLLs.
- The base64 filter name is compiled in only when the libarchive headers
  define `ARCHIVE_FILTER_B64`, so the plugin and `scan_cli` build against
  stock vcpkg headers as well as newer libarchive trees.
- Staging removes stale dependency DLLs before copying, and the
  `libiconv` / `libxml2` license texts were dropped because neither library
  is shipped any more.
- Solid RAR archives now report the complete entry list and correct
  Entries/Files/Directories/Total size values. libarchive's RAR4 reader aborts
  after the first entry with "RAR solid archive support unavailable"; a new
  metadata-only RAR4 header reader enumerates the rest. Text extract methods
  stay empty for solid RAR4 archives because their packed data is not decoded.
- New built-in `Java Version` extract column and `ClassVersion` method: reads
  the first valid `*.class` entry and reports `major - 44` (Java 8 = 52 → 8,
  Java 17 = 61 → 17, Java 21 = 65 → 21). Only the 8-byte class header is read.
  When the archive has no valid class, the method falls back to the main
  `MANIFEST.MF`: `Build-Jdk-Spec` first, then `Created-By` (`17.0.9` → 17,
  `1.8.0_202` → 8). A class header always takes precedence. This makes the
  column work for manifest-only jars such as Spring Boot fat JARs, whose
  classes live in nested jars.
- `[Extract]` accepts `Filter=` with `ext:` and `format:` clauses, e.g.
  `Filter=ext:jar format:zip`. A rule whose filter does not match reads no
  entry content at all, and entry-based methods ignore their entries too. The
  built-in `Java Version` column uses it so class entries are decompressed
  only for `.jar` files that libarchive recognizes as ZIP.

## 20261206.2

- `[Rules]` accepts `RegexPattern=` as a selector next to `Pattern=`. The
  expression is ECMAScript (same dialect as the `Regex` extract method) and is
  matched against the whole entry path; `IgnoreCase=0` makes it
  case-sensitive. A rule with both selectors matches when either one matches.
  Regexes are compiled once at plugin load.

## 20261206.1

- The `Guess` column now returns `Empty File` for zero-byte files (both the
  libarchive and ZPAQ probe paths) instead of `Regular file`.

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
