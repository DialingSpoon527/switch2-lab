# Source origins, dependencies and licenses

This is a modified **GPL-2.0-only kaiHEN derivative**, not a project-wide Unlicense grant. [LICENSE](LICENSE) is the upstream GPL text. ISC components and linked runtime code retain their own terms.

| Input | Revision / use |
| --- | --- |
| [ouncebrew/kaihen](https://github.com/ouncebrew/kaihen) | Official 20261201.1, commit `605b6ba6066fb38fa6f451a872113ab4632a59fc`; full matching source retained |
| V11 source snapshot and HEN-only split | Earlier local updater changes integrated against official 20261117.1, then merged onto 20261123, 20261128.1 and 20261201.1; historical changes summarized in REVIEW.md |
| [libounce](https://github.com/ouncebrew/libounce) | Open-source homebrew API/runtime; a separate local Switch 2 SDK was used for the December build and is not bundled |
| [ounce-devkit](https://github.com/ouncebrew/ounce-devkit) / devkitA64 | Linux SDK, GCC 16.1.0, ELF/NSO/NRO/NACP tools; not bundled |
| libkaihen | Included kaiHEN client/plugin API sources under ISC; notice in `libkaihen/LICENSE` and `LICENSES/libkaihen-ISC.txt` |
| GNU Make, Python 3.10+, G++ | Build helper and host tests; Git provides the three-way source merge |
| [Official companion release](https://github.com/ouncebrew/kaihen/releases/tag/20261201.1) | Matching hbloader/hbmenu/shared libraries and companion licenses; downloaded or supplied separately |

Input SHA-256 values:

- Bundled pristine 20261201.1 merge baseline made from the official Git tag: `fc1ba287d6bf617091e1b182aa4ddecbf9bfa5224284aec0c6ee9eaab50ae7c8`.
- Official 20261201.1 companion ZIP: `352ab7668b3bea2aa096718bc9aef687880dcddac31ca634b1229c5d6559d1be`.
- Supplied HEN-only source split: `c308957a14a8aea25c1e3f59a45d0e0d091698dd3c0f8615c50b2a279b433097`.

The original [upstream README](UPSTREAM-README.md), source license markers, API license, release-license collection and pristine source archive retain their original origin and terms. No original authorship is claimed for upstream code. Changes authored for this updater are offered under the corresponding project/file licenses; this cannot waive third-party rights. The preserved `out/` binaries and their notices belong to the earlier November runtime; the December source revision does not replace those binaries.

The included binaries contain linked runtime code. Notices are in [LICENSES](LICENSES/): libounce ISC, libnx ISC, libkaihen ISC, mimalloc MIT, newlib's copyright/license collection, and GCC's runtime exception plus GPLv3 text. The newlib notice originates from [its official collection](https://sourceware.org/newlib/COPYING.NEWLIB); GCC notices originate from [GCC source](https://github.com/gcc-mirror/gcc/blob/master/COPYING.RUNTIME). Keep the applicable notices with redistributed binaries.

No Nintendo firmware/game/save content, signed system policy, proprietary SDK, private key or capture is included. The running console supplies any signed policy used to construct a launch package; generated packages are not bundled here. SDK dependencies are obtained separately from their legitimate upstream projects.

## Plugin manager and examples

The plugin-manager/lifecycle changes originated in supplied Project 2 source snapshots, including correction revision 2026112502, then were integrated with the HEN-only updater and revised to combined manager build 2026112505. The corrected input archive SHA-256 is `5fd69becbd0864834473deb67e009cb6f9b8288a18a556ceea8f0d7bfb6d0167`. This records source origin; private handoff documents and conversations are not included. No upstream authorship is claimed.

The example C sources and Makefiles in `plugin-tools/examples/` retain their **MIT** markers. [MIT text](LICENSES/plugin-examples-MIT.txt). No additional copyright-holder notice was supplied with those example files. The lifecycle/runtime API retains ISC markers and the existing [libkaihen notice](libkaihen/LICENSE). Test shims and fixtures retain any file-level notices. The authored SVG/JPEG icon and rendering source contain no third-party game artwork.

All seven preserved November binaries retain their applicable linked-runtime notices in [LICENSES](LICENSES/). The repository Unlicense does not waive third-party terms. The merged 20261201.1 source is the current build input; the older patch overlays are not bundled.
