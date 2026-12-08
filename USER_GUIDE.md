# wdx_libarchive — User Guide

`wdx_libarchive` is a **read-only** Total Commander content plugin (WDX) that
turns archive metadata into file-list columns. It reads archives **in memory**:

- it never creates, modifies or repacks an archive;
- it never extracts files to disk;
- it never executes anything from inside an archive.

It works in Total Commander (32- and 64-bit) and in Double Commander.

---

## 1. Quick start

1. Open `wdx_libarchive.zip` inside Total Commander. `pluginst.inf` installs the
   binary matching the running bitness and registers it as a content plugin.
2. Open any folder containing archives.
3. Right-click the column header → **Configure Custom Columns…** → **New**,
   then add columns from the `wdx_libarchive` plugin.
4. Without any configuration you get the **Format / Compression / Guess /
   Entries / …** core columns and twelve JAR/OSGi/Java extract columns.

No INI file is needed. The default column set is complete and works out of the
box; the INI only exists to add *your own* columns.

---

## 2. Supported formats

The plugin uses [libarchive](https://libarchive.org/) plus a bundled ZPAQ
reader. The exact set depends on the `archive.dll` in the plugin folder; the
current build (vcpkg libarchive 3.8.9 for both bitnesses) covers:

### Containers (entry lists, counts, sizes, dates, text extraction)

| Family | Examples / notes |
|---|---|
| ZIP and ZIP-based | `.zip`, `.jar`, `.war`, `.ear`, `.apk`, `.ipa`, `.odt/.ods/.odp`, `.docx/.xlsx/.pptx`, `.epub`, `.nupkg`, `.whl`, `.cbz`, `.xpi` |
| 7-Zip | `.7z` |
| RAR | `.rar` (RAR4 and RAR5, see limitations below) |
| TAR | `.tar`, `.tgz`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`, `.tar.lz4`, … |
| CAB | `.cab` |
| ISO 9660 | `.iso` (detected by extension, the signature is outside the detect window) |
| CPIO | `.cpio` |
| RPM | `.rpm` |
| XAR | `.xar` |
| Others | `ar` (`.a`, `.deb`), `lha`/`lzh`, `shar`, `mtree`, `warc` |

### Single compressed files

These are one compressed stream, not a container. The plugin reports the
compression filter and treats the payload as one pseudo-entry: `Entries` and
`Files` read 1, the entry list shows the name stored in the stream header when
there is one (gzip) or `data` otherwise (xz, bzip2, zstd, lz4, compress), and
the unpacked size is unknown, so `Total size` stays 0. Use `Packed size` for
the file size on disk.

`.gz` (gzip), `.bz2` (bzip2), `.xz` / `.lzma` (LZMA), `.zst` (Zstandard),
`.lz4`, `.Z` (compress). The libarchive build also recognizes `lzip`, `lzop`,
`uu`/`base64`; `lrzip` and `grzip` need their external programs and are of
little practical use on Windows.

### ZPAQ

A file whose content starts with the ZPAQ block tag (`7kSt`, or the older
`zPQ`) is handled by the bundled public-domain ZPAQ reader, **not** by
libarchive. The extension alone is not enough, so an empty or renamed `.zpaq`
file is classified as `Empty File` / `Regular file` instead of failing. An
encrypted ZPAQ archive has no readable tag and is therefore reported as a
regular file. Besides the normal columns the reader exposes the journal version
history (`Version newest`, `Version prev`, `Version 2`, `Version nb`).

### What is not (fully) supported

| Situation | Behavior |
|---|---|
| WIM | libarchive has no WIM reader. `.wim` is only in the detect string so the `Guess` column can run; the file is classified as `Regular file` and no entries are read. |
| Solid RAR4 | libarchive aborts after the first entry (no solid decoding). A built-in, metadata-only fallback walks the RAR header chain, so **entries/files/dirs/sizes are correct** and `Scan complete` stays `Yes`; content extract methods (`JAR …`, `OSGi …`, `Java Version`) stay empty because packed data is never decoded. |
| RAR5 with a dictionary above 64 MiB | libarchive rejects the header at the first entry. The columns show an error / stay empty (no counts at all) rather than wrong counts. |
| Encrypted archives | The entry list can often still be read (headers are usually not encrypted), and `Encrypted` becomes `Yes`; **entry contents cannot be read**, so content extract columns (`JAR …`, `OSGi …`, `Java Version`) stay empty. Archives with encrypted headers cannot be enumerated at all. |
| Multi-volume archives | Only a single file is opened; later volumes are not followed. |
| A file that is not an archive | All scan columns stay empty and `Guess` says `Regular file`. |

### The `Guess` column

`Guess` gives a short, stable classification independent of the long
descriptive format name:

| Value | Meaning |
|---|---|
| `ARCHIVE zip`, `ARCHIVE 7z`, `ARCHIVE rar`, `ARCHIVE rar5`, `ARCHIVE cab`, `ARCHIVE iso`, `ARCHIVE cpio`, `ARCHIVE tar`, `ARCHIVE xar`, … | a container was recognized |
| `ARCHIVE tar+gzip`, `ARCHIVE tar+zstd` | container inside a compression filter |
| `ARCHIVE gzip`, `ARCHIVE xz`, `ARCHIVE zstd`, … | a single compressed file |
| `ARCHIVE zpaq` | ZPAQ journal |
| `Empty File` | zero-byte file |
| `Regular file` | libarchive found no container and no compression filter |

This makes `Guess` the column to sort or search by when you want to find files
whose extension lies about their content (or whose content lies about their
extension).

---

## 3. Columns available out of the box

### Core columns (always present, 20 + 1)

| Column | Type | Notes |
|---|---|---|
| `Format` | text | descriptive libarchive format name (e.g. `ZIP 2.0 (deflate)`) |
| `Compression` | text | outer filters, e.g. `none`, `gzip`, `xz + gzip` |
| `Library version` | text | libarchive version, or `libzpaq 7.15` for `.zpaq` |
| `Guess` | text | see the table above |
| `Entries` | number | entries incl. directories |
| `Files` | number | regular file entries |
| `Directories` | number | directory entries |
| `Total size` | number, bytes/KB/MB/GB | sum of uncompressed entry sizes |
| `Packed size` | number, bytes/KB/MB/GB | size of the archive file itself |
| `Compression ratio` | number | `Total size : Packed size`, shown as `2.34:1` |
| `Newest entry` | date | newest modification time inside the archive |
| `Oldest entry` | date | oldest modification time |
| `Largest entry name` | text | path of the largest entry |
| `Largest entry size` | number, bytes/KB/MB/GB | unpacked size of that entry |
| `Encrypted` | yes/no | an encrypted libarchive entry |
| `Scan complete` | yes/no | `No` after a timeout, limit or read error |
| `Version newest` | date | ZPAQ journal only |
| `Version prev` | date | ZPAQ journal only |
| `Version 2` | date | ZPAQ journal only |
| `Version nb` | number | number of versions (1 for everything except ZPAQ) |
| `Entry list` | full text | newline-separated entry paths; last field, searchable |

### Default extract columns (12)

These are defined by the built-in defaults and by
`wdx_libarchive.ini.sample`. They apply to JAR/WAR/EAR/Spring Boot and OSGi
bundles; for other archives they are simply empty.

| Column | What it shows |
|---|---|
| `JAR Main Class` | `Main-Class` from `META-INF/MANIFEST.MF` |
| `JAR Start Class` | `Start-Class` (Spring Boot launcher) |
| `JAR Version` | `Implementation-Version` |
| `JAR Class-Path` | `Class-Path` items joined with `, ` |
| `JAR Class-Path Count` | number of `Class-Path` items |
| `Embedded Libs Count` | `.jar` files under `BOOT-INF/lib/`, `WEB-INF/lib/`, `lib/` |
| `Embedded Libs` | their paths, newline-separated (full text) |
| `OSGi Import Count` | number of `Import-Package` items |
| `OSGi Import` | the items without `;version=…` (full text) |
| `OSGi Require Count` | number of `Require-Bundle` items |
| `OSGi Require` | the items without `;version=…` (full text) |
| `Java Version` | Java release from the first `*.class` header (`major - 44`: 52 → 8, 61 → 17); read only for `.jar` files that really are ZIP archives |

### Behavior worth knowing

- **Delayed values.** The first time a slow column is requested, the plugin
  returns *delayed*; Total Commander re-asks in the background and fills the
  value. A blank cell that fills a moment later is normal.
- **Full-text fields are always last** in the field list (a WDX requirement).
  They are the fields that support free-text "contains" search in *Find Files →
  Plugins*.
- **Sizes.** Core size columns offer bytes/KB/MB/GB (choose the unit in the
  column editor). Custom rule/extract size columns are plain bytes.
- **Non-archives.** For a regular file every scan column is empty by design;
  only the four probe columns (`Format`, `Compression`, `Library version`,
  `Guess`) are always answered.
- **Zero-byte files.** Total Commander does not query content plugins for them,
  so they show blank even though the plugin would answer `Empty File`.

---

## 4. Updating the external DLLs

`archive.dll` and its codec DLLs are **not** inside the plugin binary. They are
loaded at runtime, so they can be replaced without rebuilding or reinstalling
the plugin (any ABI-compatible libarchive **3.x**).

### Where the files live

Two layouts are supported and detected automatically:

| Install style | Layout |
|---|---|
| Combined package (`pluginst.inf`, both bitnesses in one folder) | `wdx_libarchive.wdx` / `.wdx64` at the folder root, 64-bit DLLs in `64\`, 32-bit DLLs in `32\` |
| Per-architecture install (`install.ps1 -Architecture 32` / `64`) | plugin and its DLLs side by side in `wdx_libarchive32\` or `wdx_libarchive64\` |

The plugin first looks for `archive.dll` next to itself, then in its own
bitness subfolder (`64\` or `32\`). The DLL's own dependencies are resolved
from the same folder.

### Current runtime set

With the vcpkg libarchive build the complete set is **six** files:

```
archive.dll  libz.dll  bz2.dll  liblzma.dll  lz4.dll  zstd.dll
```

There is no `libxml2.dll` / `iconv-2.dll` any more: libarchive's XML support
(XAR) uses the Windows `XmlLite.dll`. `pcre2-*.dll` belong to `bsdtar` and are
**not** needed.

### Rules for replacing them

1. **Match the bitness.** 64-bit plugin → `archive.dll` + codecs from an x64
   build (`64\`); 32-bit plugin → x86 (`32\`). A wrong-bitness DLL makes the
   plugin report an error for every archive.
2. **Keep the file names.** `archive.dll` imports `libz.dll`, `bz2.dll`, … by
   name. Builds that ship `libzstd.dll` / `zlib1.dll` / `libbz2.dll` must be
   renamed.
3. **Same folder as the plugin** (or its `64\` / `32\` subfolder), together
   with the codecs it needs.
4. **Close Total Commander first.** A loaded DLL is locked. If TC is set to
   minimize to the tray, closing the window does not exit it — use *File →
   Exit* or the tray menu. If the file is still locked, renaming the old DLL
   (e.g. `archive.dll` → `archive.old.dll`) usually lets you drop the new one
   in; the old image stays mapped until TC exits.
5. No INI change is required. After restart, `Library version` shows the new
   libarchive version.

Updating only a codec (for example a security fix in `zstd.dll`) works the
same way: replace that one DLL, restart TC. The plugin itself does not need to
be touched.

---

## 5. Custom columns with `wdx_libarchive.ini`

Use the INI when you need columns that are specific to *your* archives — a
game's `.pak` files, a video ISO, a vendor's plugin package, a JAR layout of
your own.

### Setup

1. Copy `wdx_libarchive.ini.sample` to `wdx_libarchive.ini` **next to the
   plugin binary**.
2. Edit it, save, and restart Total Commander (the file is read once at plugin
   load).
3. Add the new columns to your custom-column view.

The plugin never writes the INI. If the file is absent or a rule is invalid,
the plugin keeps working with defaults. An INI that only changes `[Limits]` or
`[Rules]` keeps the built-in JAR/OSGi extract columns. The `[Extract]` section
is authoritative when it is present: its `Count` selects the columns, and
`Count=0` removes all of them. Copy the sample and edit it rather than starting
from an empty file unless that is what you want.

### `[Limits]`

All values are optional.

| Key | Default | Meaning |
|---|---|---|
| `MaxEntryBytes` | 1048576 (1 MiB) | bytes read from one entry for a content extractor (hard max 16 MiB; `ClassVersion` reads only the 8-byte class header and the manifest for its fallback) |
| `MaxTotalExtractBytes` | 33554432 (32 MiB) | total bytes one archive scan may read for extraction |
| `ScanTimeoutMs` | 15000 | stop scanning after this many ms (`Scan complete` becomes `No`) |
| `MaxEntries` | 500000 | entries inspected per archive |
| `MaxRegexBytes` | 65536 | prefix of an entry handed to a `Regex` method |
| `CacheEntries` | 65536 | cached file versions |
| `CacheEvictSeconds` | 3600 | drop cached versions idle this long (0 = never by time) |
| `CacheMaxMB` | 256 | soft memory budget for the cache (0 = unlimited) |

### `[Rules]` — columns computed from entry paths

A rule scans the archive's entry list and produces one column. Enable the
first N with `Count=N`; each rule `K` uses keys `K_Name`, `K_Pattern` (or
`K_RegexPattern`), `K_Kind`, `K_Type`.

| Kind | Type | Value |
|---|---|---|
| `Contains` | boolean | at least one entry matches |
| `Count` | numeric | number of matching entries |
| `TotalSize` | numeric | sum of uncompressed sizes of matching entries (**bytes**) |
| `Newest` | datetime | newest modification time among matching entries |
| `FirstName` | string | first matching path |
| `EntryList` | fulltext | newline-separated matching paths (always full text) |

Selectors:

- `Pattern=` is a case-insensitive glob over the **whole entry path**:
  `*` (any text, including `/`), `?` (one character), `|` alternatives.
  `pluginst.inf` matches only a root entry; `*/pluginst.inf` or
  `**/pluginst.inf` match nested ones.
- `RegexPattern=` is one ECMAScript regular expression over the whole path,
  case-insensitive unless `IgnoreCase=0`. Use `.*` at open ends, e.g.
  `.*\.(jar|war|ear)$`. If both selectors are present, either may match.

Example:

```ini
[Rules]
Count=3

1_Name=Has executables
1_Pattern=*.exe|*.dll|*.bat|*.cmd
1_Kind=Contains
1_Type=boolean

2_Name=Nested archives
2_Pattern=*.zip|*.jar|*.7z|*.rar
2_Kind=Count
2_Type=numeric

3_Name=Unpacked log bytes
3_RegexPattern=.*\.log$
3_Kind=TotalSize
3_Type=numeric
```

### `[Extract]` — columns read from entry contents

An extract rule produces one column from archive entries. Enable the first N
with `Count=N`; each rule `K` uses `K_Name`, `K_Method`, `K_Type`, and an
entry selector:

- `Entry=PATH` — exact entry path, **case-sensitive**
- `EntryPattern=GLOB` — case-insensitive glob with `|` alternatives

| Method | Reads | Returns |
|---|---|---|
| `ManifestKey` | `Key=` from the main section of a JAR manifest | the value |
| `ManifestList` | same key, split by `Separator=` | items joined with `, ` (full text newline-separated) |
| `ManifestListCount` | same key | number of items |
| `PropertiesKey` | `Key=` from a Java `.properties` file | the value (continuations/escapes handled) |
| `Regex` | the entry text, matched with `Key=` as an ECMAScript regex | capture group 1, or the whole match |
| `EntryCount` | entry headers only | number of matching entries |
| `EntrySize` | entry headers only | total uncompressed bytes of matching entries |
| `EntryNewest` | entry headers only | newest mtime among matching entries |
| `EntryList` | entry headers only | newline-separated paths (full text) |
| `FirstName` | entry headers only | first matching path |
| `ClassVersion` | the 8-byte header of the first valid `*.class` entry; with no valid class, the main `MANIFEST.MF` (`Build-Jdk-Spec`, then `Created-By`) | Java release (`major - 44`: 52 → 8, 61 → 17, 65 → 21; `17.0.9` → 17, `1.8.0_202` → 8) |

Optional keys: `Separator=space|comma|semicolon|newline|tab|<char>`,
`StripParameters=1` (drop `;version=…`), `IgnoreCase=1` (for `Regex`),
`Filter=…` (archive-level gate, see below).
Content methods read bounded content: `MaxEntryBytes` per entry,
`MaxRegexBytes` for `Regex`, `MaxTotalExtractBytes` per scan. If several
entries match the selector, the **first matching entry wins**. `ClassVersion`
is the exception: a matching entry with an invalid header does not end the
search, and when no valid class exists the main `MANIFEST.MF` supplies the
value from `Build-Jdk-Spec` or, failing that, `Created-By`. That makes the
`Java Version` column work for manifest-only jars such as Spring Boot fat JARs
whose classes live in nested jars; a class header always takes precedence over
the manifest.

#### `Filter=` — limit extraction to matching archives

A rule can require the archive itself to match before any entry is inspected:

```ini
12_Name=Java Version
12_EntryPattern=*.class
12_Method=ClassVersion
12_Filter=ext:jar format:zip
12_Type=numeric
```

Clauses are separated by whitespace or `;` and are all ANDed:

- `ext:jar|war` — extension after the last dot, case-insensitive
- `format:zip|tar` — archive format token

`format:` matches the base token (`zip`, `tar`, `7z`, `rar`, `rar5`, `iso`,
`cab`, `lha`, `xar`, `warc`, `cpio`, `ar`, `mtree`, `shar`, `raw`, `empty`;
`zpaq` for ZPAQ, `rar` for the RAR4 header fallback) and the full token with
filters (`tar+gzip`). For a compressed single file the token is the outer
filter (`gzip`, `xz`, `zstd`, …). A non-matching file never has its entry
content read — this applies to entry-based methods too, not only to text and
`ClassVersion` rules.

Without `Filter=` the rule behaves as before: the archive type does not
matter, only the entry selector does.

Example — read the Maven coordinates from a `pom.properties`:

```ini
[Extract]
Count=2

1_Name=Pom artifactId
1_EntryPattern=META-INF/maven/*/*/pom.properties
1_Method=PropertiesKey
1_Key=artifactId
1_Type=string

2_Name=Pom version
2_EntryPattern=META-INF/maven/*/*/pom.properties
2_Method=PropertiesKey
2_Key=version
2_Type=string
```

### Notes and gotchas

- Only rules `1_…` through `N_…` are read (`Count=N`). An invalid rule is
  skipped without shifting the others; a rule numbered above `Count` is
  ignored.
- A rule needs `Name` and a selector; a rule with neither is skipped.
- Field names are sanitized: the plugin replaces `.`, `|` and `:` with spaces
  in column names.
- Field **order** is fixed: core, rules, extracts, then all full-text fields.
  Changing the INI can shift field indexes, so after adding/removing rules
  re-open the custom-column editor and re-pick the affected columns.
- `Entry=` is case-sensitive; Windows-authored archives often use `Plugins\…`
  or `META-INF/MANIFEST.MF` exactly — when unsure use `EntryPattern=`.
- Only one entry text is used per text-extract rule (first match). To collect
  many entries, use `EntryList`.
- `EntryList`, `Embedded Libs`, `OSGi Import` and friends are **full-text**
  fields: they return multi-line text and are primarily meant for *Find Files →
  Plugins* text search. In a column expect the text to be truncated to one
  line.

---

## 6. Worked column samples

Each block is a **fragment to merge** into `wdx_libarchive.ini.sample`, not a
complete replacement file. Two rules matter:

- `[Rules]`: merge the rules and set `Count` to the highest rule number you
  keep.
- `[Extract]`: when the section is present its `Count` is authoritative — the
  plugin does **not** merge the built-in defaults. Keep the sample's twelve
  entries, append new ones at `13`, `14`, … and raise `Count` accordingly. An
  INI without an `[Extract]` section keeps the built-in twelve columns; add
  the section with `Count=0` to remove them deliberately.

Restart Total Commander after merging.

### 6.1 Spring Boot / Java release audit

Useful when checking a folder of services before deployment: which one is the
real launcher, how many libraries are embedded, how big they are.

```ini
[Rules]
Count=3

1_Name=Has nested JARs
1_Pattern=BOOT-INF/lib/*.jar|WEB-INF/lib/*.jar|lib/*.jar
1_Kind=Contains
1_Type=boolean

2_Name=Nested JAR count
2_Pattern=BOOT-INF/lib/*.jar|WEB-INF/lib/*.jar|lib/*.jar
2_Kind=Count
2_Type=numeric

3_Name=Nested JAR bytes
3_Pattern=BOOT-INF/lib/*.jar|WEB-INF/lib/*.jar|lib/*.jar
3_Kind=TotalSize
3_Type=numeric

[Extract]
; keep rules 1..12 from the sample, append these two at 13 and 14
Count=14

13_Name=Spring Boot version
13_Entry=META-INF/MANIFEST.MF
13_Method=Regex
13_Key=Spring-Boot-Version:\s*(\S+)
13_IgnoreCase=1
13_Type=string

14_Name=Build JDK
14_Entry=META-INF/MANIFEST.MF
14_Method=ManifestKey
14_Key=Build-Jdk-Spec
14_Type=string
```

Suggested view: `JAR Main Class`, `JAR Start Class`, `Spring Boot version`,
`Nested JAR count`, `Nested JAR bytes`, `Total size`, `Newest entry`.

### 6.2 Security / hygiene triage

Find archives that carry executables, nested archives, or were only partially
scanned.

```ini
[Rules]
Count=4

1_Name=Has executables
1_Pattern=*.exe|*.dll|*.scr|*.bat|*.cmd|*.ps1|*.vbs|*.js
1_Kind=Contains
1_Type=boolean

2_Name=Executables
2_Pattern=*.exe|*.dll|*.scr|*.bat|*.cmd|*.ps1|*.vbs|*.js
2_Kind=Count
2_Type=numeric

3_Name=Nested archives
3_RegexPattern=.*\.(zip|jar|war|7z|rar|tar|gz)$
3_Kind=Count
3_Type=numeric

4_Name=Suspicious paths
4_RegexPattern=.*(autorun\.inf|desktop\.ini|\.lnk|/\.\./).*
4_Kind=Contains
4_Type=boolean
```

Suggested view: `Guess`, `Encrypted`, `Scan complete`, `Has executables`,
`Executables`, `Nested archives`, `Suspicious paths`, `Largest entry name`,
`Largest entry size`.

Sort by `Executables` descending, and sort by `Scan complete` (or search it
with *Find Files → Plugins*) to see archives that need a second look — a
timed-out scan can hide entries.

### 6.3 ISO / video library

Classify ISOs by content without mounting them.

```ini
[Rules]
Count=4

1_Name=Videos
1_Pattern=*.mkv|*.mp4|*.avi|*.m2ts|*.vob|*.mov
1_Kind=Count
1_Type=numeric

2_Name=Video bytes
2_Pattern=*.mkv|*.mp4|*.avi|*.m2ts|*.vob|*.mov
2_Kind=TotalSize
2_Type=numeric

3_Name=Newest video
3_Pattern=*.mkv|*.mp4|*.avi|*.m2ts|*.vob|*.mov
3_Kind=Newest
3_Type=datetime

4_Name=Has disc menu
4_RegexPattern=.*(BDMV|VIDEO_TS)/.*
4_Kind=Contains
4_Type=boolean

[Extract]
; keep rules 1..12 from the sample, append this one at 13
Count=13

13_Name=First video
13_EntryPattern=*.mkv|*.mp4|*.avi|*.m2ts|*.vob
13_Method=FirstName
13_Type=string
```

Suggested view: `Guess`, `Videos`, `Video bytes`, `Newest video`,
`Has disc menu`, `First video`, `Total size`, `Compression ratio`.

### 6.4 Game / mod package inspection

Check what a mod archive actually brings, regardless of how it is named.

```ini
[Rules]
Count=4

1_Name=Mod payload
1_Pattern=*.esp|*.esm|*.bsa|*.ba2|*.pak|*.ucas|*.utoc
1_Kind=Count
1_Type=numeric

2_Name=Scripts
2_Pattern=scripts/*.pex|Scripts/*.pex|*.psc
2_Kind=Count
2_Type=numeric

3_Name=Textures
3_RegexPattern=.*(textures|materials)/.*\.(dds|png|tga)$
3_Kind=Count
3_Type=numeric

4_Name=Newest asset
4_Pattern=*
4_Kind=Newest
4_Type=datetime
```

Suggested view: `Guess`, `Mod payload`, `Scripts`, `Textures`,
`Newest asset`, `Total size`, `Packed size`.
Textures can be many; a fast `Count` costs nothing extra because it comes from
the entry headers already read during the scan.

### 6.5 Total Commander plugin package validation

Verify a plugin ZIP before publishing.

```ini
[Rules]
Count=4

1_Name=Auto-installable
1_Pattern=pluginst.inf
1_Kind=Contains
1_Type=boolean

2_Name=Plugin binaries
2_Pattern=*.wdx|*.wdx64|*.wcx|*.wcx64|*.wfx|*.wfx64|*.wlx|*.wlx64
2_Kind=Count
2_Type=numeric

3_Name=Has 64-bit binary
3_Pattern=*.wdx64|*.wcx64|*.wfx64|*.wlx64
3_Kind=Contains
3_Type=boolean

4_Name=Libraries
4_Pattern=*.dll
4_Kind=Count
4_Type=numeric

[Extract]
; keep rules 1..12 from the sample, append these two at 13 and 14
Count=14

13_Name=Package type
13_Entry=pluginst.inf
13_Method=Regex
13_Key=type=([^\r\n]+)
13_IgnoreCase=1
13_Type=string

14_Name=Default install dir
14_Entry=pluginst.inf
14_Method=Regex
14_Key=defaultdir=([^\r\n]+)
14_IgnoreCase=1
14_Type=string
```

Suggested view: `Auto-installable`, `Plugin binaries`, `Has 64-bit binary`,
`Libraries`, `Package type`, `Default install dir`, `Scan complete`.

---

## 7. Adding a column in Total Commander

1. Right-click any column header → **Configure Custom Columns…**
2. Click **New**, give the view a name (e.g. `Archives`).
3. Click **Add column**, then in the field list open the `wdx_libarchive`
   group and pick the field. For size fields choose the unit (bytes/KB/MB/GB)
   in the same dialog. Full-text fields (`Entry list`, `Embedded Libs`, …) are
   meant for search; if your Total Commander version does not list them in the
   column editor, use them in the *Find Files → Plugins* tab instead.
4. Set the width, alignment and sorting; click **OK**.
5. Switch to the view via **View → Custom Columns → Archives** (Total
   Commander also shows a keyboard shortcut in that menu).

To search instead of browse: **Find Files (Alt+F7) → Plugins tab**, select
`wdx_libarchive`, choose a full-text field (`Entry list`, `Embedded Libs`,
`OSGi Import`, …) or a normal field, and combine conditions with other tabs.

---

## 8. Performance, caching and limits

- The plugin performs **one scan per file version** and caches the result.
  The cache key is the case-folded path plus size and modification time, so
  touching or changing a file invalidates it automatically.
- All columns for that file version share the same scan, including the
  full-text ones. Sorting by several archive columns costs one read per file,
  not one per column.
- The first request for an expensive column returns *delayed*; Total Commander
  completes it in the background. This is why columns can appear empty for a
  moment. Full-text columns follow the same rule, but a content search asks for
  the value synchronously, so search results are always complete.
- The cache defaults to 64K versions, idle eviction after one hour and a
  256 MiB soft budget; least-recently-used entries go first. Tune it with
  `CacheEntries`, `CacheEvictSeconds`, `CacheMaxMB`.
- `Scan complete = No` means the scan stopped early: timeout
  (`ScanTimeoutMs`), `MaxEntries`, extraction budget, or a read error. The
  counts describe only what was read before stopping.
- Changing the INI requires a plugin reload or a Total Commander restart.

---

## 9. Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `Format` and `Compression` are empty for everything; `Guess` may still work for `.zpaq` | `archive.dll` missing, wrong bitness, or in the wrong folder. Check that it sits next to the plugin or in `64\`/`32\` and matches the plugin's bitness. |
| Archive columns are empty but `Guess` says `Regular file` | The file is not an archive the bundled libarchive recognizes; nothing is wrong. |
| Content extract columns stay empty | Encrypted archive, solid RAR4 (metadata-only fallback), the entry path does not match the rule selector, or the archive does not match the rule's `Filter=` (e.g. `Java Version` on a `.zip` that is not a `.jar`). |
| `Scan complete = No` | Timeout or limits; raise `ScanTimeoutMs` / `MaxEntries` / `MaxTotalExtractBytes` and restart TC. |
| A new INI column does not appear | The INI was not loaded (wrong file name/location) or TC was not restarted. It must be named exactly `wdx_libarchive.ini` beside the plugin. |
| An existing column now shows another value | Field indexes shifted after editing `Count`. Re-open the custom-column editor and re-pick the field. |
| DLL replacement fails with "file in use" | Total Commander (possibly in the tray) still has it loaded. Exit TC fully, or rename the old DLL and copy the new one in. |
| Zero-byte files show blank | Total Commander does not query content plugins for zero-byte files. |
| RAR5 with a very large dictionary shows nothing | Known libarchive limit (64 MiB dictionary); not a scanner bug. |
| A compressed text file (`foo.txt.gz`, ...) is reported as `mtree` | Not a bug: mtree is a plain-text format and libarchive bids on any text stream that parses as mtree (`path type=file ...`). A real `.mtree` file is classified correctly; a text file whose *content* is valid mtree syntax is genuinely ambiguous and is treated as mtree. |

More detail on installation, dependency sources and licensing: see
[INSTALL.md](INSTALL.md). Field-by-field developer notes: `CLAUDE.md`.
