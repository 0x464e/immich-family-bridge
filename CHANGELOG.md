# Changelog

## [0.4.2](https://github.com/0x464e/immich-family-bridge/compare/v0.4.1...v0.4.2) (2026-12-18)


### Features

* make allowed Immich API major versions configurable ([#8](https://github.com/0x464e/immich-family-bridge/issues/8)) ([7568c15](https://github.com/0x464e/immich-family-bridge/commit/7568c15837aa87962ef387b85bd062e673d5095b))

## [0.4.1](https://github.com/0x464e/immich-family-bridge/compare/v0.4.0...v0.4.1) (2026-11-04)


### Bug Fixes

* propagate owner asset deletions and restore recipient copies ([ac4e672](https://github.com/0x464e/immich-family-bridge/commit/ac4e672376dd64f07a14a352142fcd5f77a9c984))

## [0.4.0](https://github.com/0x464e/immich-family-bridge/compare/v0.3.1...v0.4.0) (2026-10-05)


### Features

* add reversible mirror album deletion and restoration ([fa51765](https://github.com/0x464e/immich-family-bridge/commit/fa51765458b460dd8a1a9571ca4fa077b8a96443))
* register mirrored albums through Together account sharing ([7b2fff6](https://github.com/0x464e/immich-family-bridge/commit/7b2fff6b15582ba01c3c3d613e36c516fe392220))

## [0.3.1](https://github.com/0x464e/immich-family-bridge/compare/v0.3.0...v0.3.1) (2026-09-21)


### Miscellaneous Chores

* **ci:** configure release please changelog sections ([30f2f5e](https://github.com/0x464e/immich-family-bridge/commit/30f2f5ebbe94686bcc6e534127f0d010a4c3a282))


### Code Refactoring

* separate discovery from bounded reconciliation work ([#4](https://github.com/0x464e/immich-family-bridge/issues/4)) ([6f79308](https://github.com/0x464e/immich-family-bridge/commit/6f793088cbaf070cb111f5a4687e31b069c4687c))

## [0.3.0](https://github.com/0x464e/immich-family-bridge/compare/v0.2.0...v0.3.0) (2026-09-21)


### Features

* mirror Immich stacks ([acf1419](https://github.com/0x464e/immich-family-bridge/commit/acf1419be5120ae351d12192e5b7d0e838782971))

## [0.2.0](https://github.com/0x464e/immich-family-bridge/compare/v0.1.0...v0.2.0) (2026-09-19)


### Features

* resolve shared Immich links across members ([73749e7](https://github.com/0x464e/immich-family-bridge/commit/73749e7a87ed0dc8308a6123217a2d7af205a2e9))

## 0.1.0 (2026-09-19)


### Features

* add family bridge service and release automation ([4d57acd](https://github.com/0x464e/immich-family-bridge/commit/4d57acd6437589552efc66f955f6954928be012b))
* add persistent read-only dry-run mode ([2c5a628](https://github.com/0x464e/immich-family-bridge/commit/2c5a62847f2da51510e47e063379ad762e62fb04))
* automatically provision configured Together albums ([4c3e564](https://github.com/0x464e/immich-family-bridge/commit/4c3e5648084f6b9286ccf652736158ea78f48541))
* reconcile shared albums and hard-linked assets ([353d577](https://github.com/0x464e/immich-family-bridge/commit/353d577b4e6f5cecc7f0e5d9016695f2ade20289))
* serve bridge HTTP API on port 6773 ([a75a788](https://github.com/0x464e/immich-family-bridge/commit/a75a7882e8e4b00d825a91bbd25adb09eecf996b))
* show continuous dry-run previews ([d5c17b5](https://github.com/0x464e/immich-family-bridge/commit/d5c17b51274a21a81207ddc60e289b68972d5c3e))
* support XMP sidecar components ([6872bf0](https://github.com/0x464e/immich-family-bridge/commit/6872bf04159dc41799e638240cf46e2cd0a68560))
* synchronize mirror album covers ([ff66ce4](https://github.com/0x464e/immich-family-bridge/commit/ff66ce4d181f1ad71a723b49f97424bd61ca61ac))


### Bug Fixes

* make crash recovery durable ([18a86a9](https://github.com/0x464e/immich-family-bridge/commit/18a86a9db2aeded1531b71b7fa1380cabe663cc6))
* make Together membership authoritative for shared media ([9afcce0](https://github.com/0x464e/immich-family-bridge/commit/9afcce09f0d48a6e5cc1fc3762d076fe870a0f4c))
* prevent concurrent external library scans ([b058809](https://github.com/0x464e/immich-family-bridge/commit/b058809270c4541cfe1e4b618ac887efad5cc5a6))
* remove replicas no longer shared with recipients ([fb85f41](https://github.com/0x464e/immich-family-bridge/commit/fb85f41d7946fb9f37b49955fbdb86f26dcc3871))
* report pending imports as normal progress ([529f72e](https://github.com/0x464e/immich-family-bridge/commit/529f72eec55ab1a74618e533c686785a0e473876))
* safely reconcile large delayed imports ([def7d07](https://github.com/0x464e/immich-family-bridge/commit/def7d077cd4e71957d0b4ab113c016cec0d72dd5))
