# Installing wdx_libarchive

`wdx_libarchive` is a read-only Total Commander **content plugin** (WDX) that
exposes archive information as columns: format, compression, entry counts,
sizes, dates, encryption, per-archive pattern rules, text extracted from
selected entries (JAR manifests, OSGi headers, …), a "Guess" column that tells
whether a file is an archive at all, and ZPAQ support.

It is shipped for **both** architectures:

```
64\wdx_libarchive.wdx64   loaded by TOTALCMD64.EXE
32\wdx_libarchive.wdx     loaded by TOTALCMD.EXE
```

The two versions cannot share one folder because `archive.dll` is
architecture-specific, and the plugin always loads the `archive.dll` sitting
next to itself. Install them into two plugin subfolders:

```
<Total Commander>\plugins\wdx\wdx_libarchive64\
<Total Commander>\plugins\wdx\wdx_libarchive32\
```

The INI (`wdx_libarchive.ini`) is optional and is **never shipped active**:
the packages contain `wdx_libarchive.ini.sample` only. Without an active INI
the plugin uses the same built-in defaults (core columns plus the 11 JAR/OSGi
extract fields). To customize, rename/copy the sample to
`wdx_libarchive.ini` in the plugin folder and restart Total Commander.
Changing it requires a plugin reload or a Total Commander restart.

---

## Option 1: automatic install from the ZIP (recommended)

`wdx_libarchive.zip` contains a `pluginst.inf`, so Total Commander installs it
by itself:

1. Open (or double-click) `wdx_libarchive.zip` inside Total Commander.
2. Total Commander reads `pluginst.inf`, shows the plugin description and asks
   for confirmation.
3. Accept. TC extracts everything into
   `plugins\wdx\wdx_libarchive\` and registers the plugin matching the running
   TC bitness (`.wdx64` under 64-bit TC, `.wdx` under 32-bit TC).

The ZIP is universal for both bitnesses; the architecture-specific DLLs live
in `64\` and `32\` subfolders and are loaded from there. Updating is the same
procedure: open the newer ZIP and confirm. An active `wdx_libarchive.ini`
you created yourself is not part of the ZIP and is therefore preserved.

```
wdx_libarchive.zip
|-- pluginst.inf                  TC auto-install script
|-- wdx_libarchive.wdx64          64-bit plugin
|-- wdx_libarchive.wdx            32-bit plugin
|-- 64\                           archive.dll + codec DLLs (x64)
|-- 32\                           archive.dll + codec DLLs (Win32)
|-- licenses\                     third-party license texts
|-- scripts\install.ps1           optional separate-folder installer / updater
|-- wdx_libarchive.ini.sample     optional configuration template
|-- wdx_libarchive.version        version marker used by -Update
|-- update.json                   update source (GitHub repository)
|-- INSTALL.md
`-- THIRD-PARTY-NOTICES.md
```

---

## Option 2: install script (separate plugin folders)

Extract the release ZIP anywhere and run, from its root (the script also works
in a source tree, where it uses `stage\64` / `stage\32`):

```powershell
# both bitnesses, auto-detects Total Commander
powershell -ExecutionPolicy Bypass -File scripts\install.ps1

# only 64-bit, explicit Total Commander folder
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Architecture 64 -TotalCmdDir "D:\Tools\totalcmd"

# portable/custom plugin root, no Total Commander needed
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Architecture Both -PluginRoot "D:\tc\plugins\wdx"

# copy codec DLLs from a local vcpkg installation instead of the release
# (archive.dll itself always comes from stage\64 / stage\32, bin\x64 /
# bin\Win32, or the package's 64\ / 32\ folder, because vcpkg does not
# install it)
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Source Vcpkg

# allow downloading the official Zstandard / XZ Utils builds if a DLL is absent
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -DownloadMissing

# seed wdx_libarchive.ini from the sample (overwrites an existing active INI)
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -ForceIni

# see what would happen without writing anything
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -DryRun
```

The script copies the plugin, `wdx_libarchive.ini.sample`, every required DLL,
`THIRD-PARTY-NOTICES.md` and `licenses\` into each plugin folder, and verifies
the PE architecture of every binary. It does not create an active
`wdx_libarchive.ini` unless `-ForceIni` is given, so user edits are never
clobbered.

Then register the plugin:

1. Total Commander → **Configuration → Options → Plugins → Content plugins**.
2. **Add**, choose `...\wdx_libarchive64\wdx_libarchive.wdx64` (or the 32-bit
   one in `wdx_libarchive32\wdx_libarchive.wdx`).
3. In a file panel: **Show → Custom columns view → Configure**, and add any
   field (for example `Guess`, `Format`, `Total size`, `JAR Main Class`).

---

## Option 3: manual install

Either copy the whole content of the universal ZIP into
`plugins\wdx\wdx_libarchive\` (the plugin finds `64\archive.dll` or
`32\archive.dll` automatically), or use the separate-folder layout: copy
`stage\64\*` into `plugins\wdx\wdx_libarchive64\` and/or `stage\32\*` into
`plugins\wdx\wdx_libarchive32\`. Register the `.wdx64`/`.wdx` file as above.

In the separate-folder layout each folder contains:

| File | Purpose |
|---|---|
| `wdx_libarchive.wdx64` / `.wdx` | the plugin |
| `wdx_libarchive.ini.sample` | documented template; copy to `wdx_libarchive.ini` to customize |
| `archive.dll` | libarchive (loaded dynamically) |
| `libz.dll` | zlib — gzip |
| `bz2.dll` | bzip2 — bzip2 |
| `liblzma.dll` | XZ Utils — xz/lzma |
| `lz4.dll` | LZ4 |
| `zstd.dll` | Zstandard |
| `libxml2.dll` | libxml2 (XAR reading) |
| `iconv-2.dll` | libiconv (used by libxml2) |
| `licenses\`, `THIRD-PARTY-NOTICES.md` | license notices |

If a DLL is missing, the plugin keeps working for ZPAQ (built in) but shows
`<fileerror>` for libarchive formats.

---

## Updating with `-Update`

`scripts\install.ps1 -Update` checks GitHub Releases and installs only when
the published version is newer than what is already installed:

```powershell
# uses the repository configured in update.json, WDX_LIBARCHIVE_REPO or -GitHubRepo
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Update

# explicit repository
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Update -GitHubRepo owner/wdx_libarchive

# show the decision without downloading or writing anything
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Update -DryRun

# update from a local ZIP or folder (mirrors, offline, tests)
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Update -UpdateUrl .\dist\wdx_libarchive.zip

# only one bitness
powershell -ExecutionPolicy Bypass -File scripts\install.ps1 -Update -Architecture 64
```

The update source is resolved in this order: `-GitHubRepo`, the
`WDX_LIBARCHIVE_REPO` environment variable, then the `repo` field of
`update.json` next to the script (or in the extracted package). `-UpdateAsset`
selects the release asset; the default is `wdx_libarchive.zip`, falling back to
the release's only ZIP asset. `GITHUB_TOKEN` is honoured for private
repositories or to avoid API rate limits.

How a decision is made:

- The installer reads `wdx_libarchive.version` from each destination folder
  (`wdx_libarchive64` / `wdx_libarchive32`, or `64\` / `32\` inside a
  pluginst-installed `wdx_libarchive` folder).
- Versions are compared numerically (`v` prefix and `-suffix` ignored); a
  missing marker is treated as "not installed", so the first `-Update` also
  upgrades older installations that predate the marker.
- Nothing is downgraded: an installed version equal to or newer than the
  release means "already installed" and the script exits 0 without touching the
  files.
- An existing pluginst universal layout (`plugins\wdx\wdx_libarchive`) is
  detected and updated in place; no duplicate `wdx_libarchive64` /
  `wdx_libarchive32` folders are created.
- An active `wdx_libarchive.ini` is preserved; only the sample is refreshed.
- The GitHub asset's size and, when GitHub provides one, its `sha256:` digest
  are verified before extraction. `-UpdateUrl` (a direct URL, ZIP or folder) is
  an explicit override and is not digest-verified.

For the maintainer, publishing an update is:

1. Set the new number in `VERSION` (the build writes it to
   `wdx_libarchive.version` and to `version=` in `pluginst.inf`).
2. Run `scripts\build.ps1` and attach `dist\wdx_libarchive.zip` to a GitHub
   release whose tag is `v<version>` (a `v` prefix is optional).
3. Set `"repo": "owner/name"` in `update.json` once, so users do not need
   `-GitHubRepo`.

---

## Dependencies, licenses and download sources

All binaries in `64\` and `32\` are **redistributable**. BSD/MIT/zlib/0BSD
components require their copyright notice, which is included; `iconv-2.dll`
is LGPL-2.1 and is shipped unmodified with its license and a source pointer.
See `THIRD-PARTY-NOTICES.md` and `licenses\`.

| Runtime file | Project | Version | License | Upstream / download |
|---|---|---|---|---|
| `archive.dll` | libarchive | 3.9.0dev | BSD-2 | https://libarchive.org/downloads/ · https://github.com/libarchive/libarchive/releases |
| `libz.dll` | zlib | 1.4 | Zlib | https://zlib.net/ (source) |
| `bz2.dll` | bzip2 | 1.0.8 | bzip2 | https://sourceware.org/bzip2/ (source) |
| `liblzma.dll` | XZ Utils | 5.8.5 | 0BSD | https://github.com/tukaani-project/xz/releases/download/v5.8.5/xz-5.8.5-windows.zip |
| `zstd.dll` | Zstandard | 1.6.0 | BSD-3 | https://github.com/meta/zstd/releases/download/v1.6.0/zstd-v1.6.0-win64.zip (and `-win32.zip`) |
| `lz4.dll` | LZ4 | 1.11.1 | BSD-2 | https://github.com/lz4/lz4/releases (source; the win64 ZIP contains only `lz4.exe`) |
| `libxml2.dll` | libxml2 | 2.15.4 | MIT | https://gitlab.gnome.org/GNOME/libxml2/-/releases (source) |
| `iconv-2.dll` | GNU libiconv | 1.19 | LGPL-2.1+ | https://www.gnu.org/software/libiconv/ (source) |

Only Zstandard and XZ Utils publish ready-made Windows DLLs. For the other
libraries either use the DLLs bundled in `stage\64` / `stage\32`, or build
them with [vcpkg](https://vcpkg.io/):

```powershell
vcpkg install zlib bzip2 liblzma zstd lz4 libxml2 libiconv --triplet x64-windows
vcpkg install zlib bzip2 liblzma zstd lz4 libxml2 libiconv --triplet x86-windows
```

`scripts\install.ps1 -Source Vcpkg` then copies them from
`<vcpkg>\installed\<triplet>\bin`.

### Using binaries from other builds

`archive.dll` imports fixed file names, so downloads sometimes need renaming.
The exported C symbols are the same; only the file name matters:

| Expected name | Commonly downloaded as |
|---|---|
| `zstd.dll` | `libzstd.dll` (official Zstandard ZIP, `dll\` folder) |
| `libz.dll` | `zlib.dll` / `zlib1.dll` |
| `bz2.dll` | `libbz2.dll` / `libbz2-1.dll` |
| `lz4.dll` | `liblz4.dll` |
| `iconv-2.dll` | `libiconv-2.dll` |
| `libxml2.dll`, `liblzma.dll` | same name |

The bitness must match the plugin folder (x64 DLLs in `64\`, x86 DLLs in
`32\`); `install.ps1` checks this and warns.

---

## Updating libarchive without rebuilding the plugin

`archive.dll` is delay-loaded from the plugin folder. Replace it with a newer
**3.x** build (same architecture) and restart Total Commander — the
`Libarchive version` column shows the runtime version. Keep the codec DLLs.
A 4.x ABI break would require rebuilding the plugin, but not the other DLLs.

Do not mix 32-bit and 64-bit DLLs, and do not put both plugin versions in the
same folder.

---

## Uninstall

1. Close Total Commander.
2. Remove the plugin in **Configuration → Options → Plugins → Content plugins**.
3. Delete the plugin folder: `wdx_libarchive64` / `wdx_libarchive32` (install
   script) or `wdx_libarchive` (automatic ZIP install).

The plugin never writes to archives, never extracts to disk and never executes
archive content; removing the folders leaves no other traces.
