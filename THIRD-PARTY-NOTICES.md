# Third-party notices

`wdx_libarchive` is a read-only Total Commander content plugin. It bundles or
loads the following third-party binaries. All of them are redistributable;
the full license text of each is in the `licenses\` folder.

| File in `64\` / `32\` | Project | Version | License | Notes |
|---|---|---|---|---|
| `archive.dll` | [libarchive](https://libarchive.org/) | 3.8.9 (vcpkg port) | BSD-2-Clause | see `licenses\libarchive.txt` |
| `libz.dll` | [zlib](https://zlib.net/) | 1.4 | Zlib | see `licenses\zlib.txt` |
| `bz2.dll` | [bzip2](https://sourceware.org/bzip2/) | 1.0.8 | bzip2 (BSD-like) | see `licenses\bzip2.txt` |
| `liblzma.dll` | [XZ Utils](https://tukaani.org/xz/) | 5.8.5 | 0BSD | see `licenses\liblzma.txt` |
| `zstd.dll` | [Zstandard](https://github.com/facebook/zstd) | 1.6.0 | BSD-3-Clause (dual GPLv2) | BSD option used; see `licenses\zstd.txt` |
| `lz4.dll` | [LZ4](https://github.com/lz4/lz4) | 1.11.1 | BSD-2-Clause | see `licenses\lz4.txt` |
| (compiled into the plugin) | [libzpaq](https://mattmahoney.net/dc/zpaq.html) | 7.15 | public domain / MIT | see `licenses\libzpaq.txt` |

## Redistribution summary

* **BSD / MIT / Zlib / 0BSD / public domain** components may be redistributed
  freely, provided the copyright notice and license text are included. They
  are included in `licenses\`, and the install script copies that folder into
  the plugin directory.
* libarchive's XML support (XAR) uses the Windows `XmlLite.dll`, so no
  libxml2 / libiconv DLLs are bundled or required.
* No GPL-only component is linked into the plugin: libzpaq is public domain,
  and Zstandard's BSD option is used, not its GPL option.

If you prefer not to ship third-party binaries at all, `scripts\install.ps1`
can copy them from a local vcpkg installation or download the officially
published Windows builds of Zstandard and XZ Utils (see `INSTALL.md`).
