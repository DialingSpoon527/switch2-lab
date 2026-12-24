# Combined kaiHEN source provenance

This source tree is based on [ouncebrew/kaihen](https://github.com/ouncebrew/kaihen)
at commit `94ad64a5ee27e68bcd3e2f5610e97c1947a8873f`.

The retained FS storage channel commands (108 through 111), Loader wait
adjustment, and local FS/LayeredFS fixes were ported from the maintainer's
private candidate based on upstream PR #65 (`a79ce7df2aeaac5c07327ed3056b5e5686333d7`).
The retained commands expose a copied storage handle and mediated, checked
16-byte reads and replacements for trusted homebrew. They are an experimental
addition to kaiHEN, not part of upstream's API.

`common/plugin_boot_guard.hpp` comes from
[HerXayah/okaihen](https://github.com/HerXayah/okaihen) at commit
`f4997d13dc85d13e5b2ba3d7ca7634497fa5dbdb`. Its boot-plugin integration
in `hen/source/server.cpp` is adapted to upstream's deferred boot-plugin path.
If a plugin crashes startup, the next boot checks its recorded SHA-256 and
renames that plugin's NSO to `.nso.disabled`. The guard does not manage
online behavior or account safety.

Both upstream projects mark their kaiHEN source GPL-2.0-only. Retain their
copyright notices and license when redistributing modified source. This
candidate was cross-compiled on a PC. It has not been run on a Switch 2 and
should not be represented as hardware verified.
