# HEN-only updater compatibility

This source revision uses HEN protocol 14 and manager build 2026120101 on
official kaiHEN 20261201.1. A fresh Seedsow boot initialized HEN, the custom
supervisor and LayeredFS on one console. HEN-only live replacement was not
tested with this revision. Its supervisor and controller must be rebuilt
together for any replacement experiment.

The earlier protocol-7 stack cannot be upgraded by replacing HEN alone.
Its RO lacks new upstream patch APIs and uses a different custom reader identity.
Use the reviewed matched SD migration and a fresh Seedsow launch. Never arm an
automatic updater request as part of this migration.

Future HEN-only replacement requires a compatible RO/bootstrap/supervisor, no
non-supervisor plugins running and safe game-arm quiescence. Any LayeredFS
installation attempt vetoes live HEN replacement for that boot. Removing the
disabled marker does not uninstall resident code. Restoring hook bytes does not
prove FS quiescence. Do not force hold/stop checks.

The updater changes SD staging/packages and resident process ownership. It cannot
repair NAND, restore a damaged Seedsow save or recover an unavailable entitlement.
