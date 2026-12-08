# wdx_libarchive

A **read-only** [Total Commander](https://www.ghisler.com/) WDX content plugin
that exposes archive information as columns: format, compression, entry counts,
sizes, dates, encryption, pattern-based rules, text extracted from selected
entries (JAR manifests, OSGi headers, Spring Boot libraries, …), a *Guess*
column that tells whether a file is an archive at all, and ZPAQ version
history.

It never creates or modifies an archive, never extracts to disk and never
executes archive content. Everything is read in memory.

## Features

- Archive formats through libarchive: ZIP/JAR/WAR/APK, 7-Zip, RAR, TAR and its
  compressed variants, gzip/bzip2/xz/lzma/lz4/zstd single files, CAB, ISO,
  CPIO, RPM, DEB, XAR, WARC and more.
- ZPAQ support built in, including the version-history columns.
- 64-bit and 32-bit plugin binaries; `archive.dll` is loaded from the plugin
  folder and can be replaced without rebuilding the plugin (libarchive 3.x).
- Configurable `[Rules]` (contains/count/total size/newest/entry list/first
  name) and `[Extract]` methods (manifest keys and lists, Java properties,
  regex, entry aggregates).
- Built-in columns for JAR `Main-Class`, `Start-Class`, version, `Class-Path`,
  embedded libraries and OSGi `Import-Package` / `Require-Bundle`.
- Per-file result cache keyed by path + modification time + size, with
  configurable size, idle expiry and memory budget.
- Works in Total Commander and Double Commander.

## Install

Download `wdx_libarchive.zip` from [Releases](../../releases/latest) and open it
inside Total Commander. The included `pluginst.inf` installs and registers the
binary matching the running Total Commander bitness.

Alternatively, unpack the ZIP and run:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install.ps1
```

See [USER_GUIDE.md](USER_GUIDE.md) for the full column reference, supported
formats, custom-column recipes and DLL update instructions.
See [INSTALL.md](INSTALL.md) for the manual layout, dependency details,
licensing and uninstall steps.

## Update

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Update
```

The installer checks the latest GitHub release and installs it only when it is
newer than the version already present. A newer `wdx_libarchive.zip` opened in
Total Commander also updates the plugin.

## Configuration

The plugin works without any configuration and provides the default JAR/OSGi
columns plus the Java class file version. To customize limits, add pattern
rules or change the extraction fields, copy `wdx_libarchive.ini.sample` to
`wdx_libarchive.ini` next to the plugin and restart Total Commander.

## Compatibility and packaging

Both plugin binaries are included in the release ZIP; architecture-specific
runtime DLLs live in `64\` and `32\`. `archive.dll` is delay-loaded, so an
ABI-compatible 3.x update can be dropped in without rebuilding.

Third-party components and their licenses are listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and shipped in `licenses\`.

## Source

The source code is maintained in a private repository. This repository
publishes the build artifacts, documentation and configuration samples.
