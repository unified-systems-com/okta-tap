# Changelog

## [0.3.1](https://github.com/unified-systems-com/okta-tap/compare/v0.3.0...v0.3.1) (2027-01-02)


### Bug Fixes

* require tap 0.10.0 ([36fa1e7](https://github.com/unified-systems-com/okta-tap/commit/36fa1e78171a7fda1032e795b07e165e5ab234b8))
* require tap 0.10.0 ([dcdf94d](https://github.com/unified-systems-com/okta-tap/commit/dcdf94d2ea6356033e916faaf56b9347b504272b))

## [0.3.0](https://github.com/unified-systems-com/okta-tap/compare/v0.2.1...v0.3.0) (2026-12-31)


### ⚠ BREAKING CHANGES

* requires tap 0.10 and identity_core 0.3.0; tap 0.9 and earlier are no longer supported.

### Bug Fixes

* run on tap 0.10 ([ed3ee96](https://github.com/unified-systems-com/okta-tap/commit/ed3ee96ce703855ea0075175caa0124c6c45e5c3))

## [0.2.1](https://github.com/unified-systems-com/okta-tap/compare/v0.2.0...v0.2.1) (2026-12-08)


### Bug Fixes

* raise the tap floor to v0.7.1 and identity_core to v0.2.1 (tap[#1760](https://github.com/unified-systems-com/okta-tap/issues/1760)) ([eca16a9](https://github.com/unified-systems-com/okta-tap/commit/eca16a9b53f736e65ff69ede97dcb805e290d893))
* raise the tap floor to v0.7.1 and identity_core to v0.2.1 (tap[#1760](https://github.com/unified-systems-com/okta-tap/issues/1760)) ([ca4c63e](https://github.com/unified-systems-com/okta-tap/commit/ca4c63eeb2f315c14fe59c4112e8e2e189a6f90d))

## [0.2.0](https://github.com/unified-systems-com/okta-tap/compare/v0.1.3...v0.2.0) (2026-12-02)


### ⚠ BREAKING CHANGES

* restamp the /okta page GRIFT to spine and batch version 2
* reset the schema to one 0001_baseline generated against tap v0.6.4
* spec and README say what the 0.6.4 cut-over changed
* drop the pre-reset migration chain ahead of the 0001_baseline
* move onto tap v0.6.4: floor, workflow pins, identity_core v0.2.0

### Features

* drop the pre-reset migration chain ahead of the 0001_baseline ([3bb1752](https://github.com/unified-systems-com/okta-tap/commit/3bb17526e72db5c0caa5eaf74ccabd76fa938ec6))
* move onto tap v0.6.4: floor, workflow pins, identity_core v0.2.0 ([361cffe](https://github.com/unified-systems-com/okta-tap/commit/361cffe679e4cf58a5d3638a48547adbf5663d72))
* reset the schema to one 0001_baseline generated against tap v0.6.4 ([bbe7d5e](https://github.com/unified-systems-com/okta-tap/commit/bbe7d5e3f6cb615f540f4e41378f1d5311a65098))
* restamp the /okta page GRIFT to spine and batch version 2 ([9847bb9](https://github.com/unified-systems-com/okta-tap/commit/9847bb90d5e7a3b8bfce8fe802846f54d2f37d51))
* spec and README say what the 0.6.4 cut-over changed ([01850e3](https://github.com/unified-systems-com/okta-tap/commit/01850e3d69a3947cc8141a82f4e596f8e0804c31))

## [0.1.3](https://github.com/unified-systems-com/okta-tap/compare/v0.1.2...v0.1.3) (2026-11-25)


### Bug Fixes

* ship the history event-time migration on the tap v0.5.0 floor ([2c351c6](https://github.com/unified-systems-com/okta-tap/commit/2c351c6554ec25c12ddef50e6cdeaa185bdb8625))
* ship the history event-time migration on the tap v0.5.0 floor ([a59adc5](https://github.com/unified-systems-com/okta-tap/commit/a59adc5b6c1d46879ffdfc243d96da56f97f3ca8))

## [0.1.2](https://github.com/unified-systems-com/okta-tap/compare/v0.1.1...v0.1.2) (2026-11-24)


### Features

* declare event time for every model (tap v0.4.7) ([0982b2a](https://github.com/unified-systems-com/okta-tap/commit/0982b2a6b7b03d444ab98c6e0a1ab4f40da708f1))
* declare event time for every model (tap v0.4.7) ([7b56873](https://github.com/unified-systems-com/okta-tap/commit/7b56873462e9e5fd928924369c656595accde8d9))
* tap v0.4.9 — spine copies migration, format "1" documents ([37137f2](https://github.com/unified-systems-com/okta-tap/commit/37137f27f7247d82a4c03e52b7c78b9bf6e31a2b))
* tap v0.4.9 — spine copies migration, format "1" documents ([ee4d414](https://github.com/unified-systems-com/okta-tap/commit/ee4d41410c4d4551bfd40be9732a48b979439eb7))

## [0.1.1](https://github.com/unified-systems-com/okta-tap/compare/v0.1.0...v0.1.1) (2026-11-20)


### Bug Fixes

* **ci-record:** pin identity_core to v0.1.7, the release that declares identity.protocol ([e9bcc45](https://github.com/unified-systems-com/okta-tap/commit/e9bcc457666354b59fb36466499982af45fde153))
* **ci-record:** pin identity_core to v0.1.7, the release that declares identity.protocol ([d65ec4c](https://github.com/unified-systems-com/okta-tap/commit/d65ec4c603a957c6d32aacba2dda51e747ba31f2))
