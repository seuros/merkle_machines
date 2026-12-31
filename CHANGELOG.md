# Changelog

## [0.6.4](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.6.3...merkle_machines/v0.6.4) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([edec184](https://github.com/seuros/merkle_machines/commit/edec184fd3908e097f6ceffc6e3530a2a8a1461c))

## [0.6.3](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.6.2...merkle_machines/v0.6.3) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([8dc7509](https://github.com/seuros/merkle_machines/commit/8dc7509be962e5a4ab0042cf38b5ff0b5cc6f4e5))

## [0.6.2](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.6.1...merkle_machines/v0.6.2) (2026-11-16)


### Bug Fixes

* index-free merkle survey core; Request#scope reads natively ([5e40549](https://github.com/seuros/merkle_machines/commit/5e40549c8b2bf82827a563797aa3551863da6b66))

## [0.6.1](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.6.0...merkle_machines/v0.6.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4; Refusals table delegates Schema to Mismatches ([95b4343](https://github.com/seuros/merkle_machines/commit/95b43431d4acaf8ef35c31bc5a309f7157498396))

## [0.6.0](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.5.0...merkle_machines/v0.6.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona 0.3: digests are exactly Strings

### Features

* adopt matryona 0.3: digests are exactly Strings ([446543a](https://github.com/seuros/merkle_machines/commit/446543affa559cabd1e20788a8525e977d0a8e99))

## [0.5.0](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.4.0...merkle_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2: native exact_fields readers for every value, native begin/answer/requeue, no reader or deconstruct runs

### Features

* adopt matryona-machines 0.2: native exact_fields readers for every value, native begin/answer/requeue, no reader or deconstruct runs ([b360c77](https://github.com/seuros/merkle_machines/commit/b360c775def2c804b7a4c5145cd3b7e855ff667d))

## [0.4.0](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.3.0...merkle_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* seal values, check exact classes natively, clone-then-keep requests and drains, native fields helper

### Features

* seal values, check exact classes natively, clone-then-keep requests and drains, native fields helper ([eb6ebfa](https://github.com/seuros/merkle_machines/commit/eb6ebfa88033b8f934743af11f8b370d88d60baa))

## [0.3.0](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.2.0...merkle_machines/v0.3.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* handles are issued through periscope-machines. Every instance can be built with a scope; a handle from another scope is refused before any lookup; all handle kinds of an instance share one sequence; resumed restores the sequence after a restart. A request from another survey answers Stale.

### Features

* scope sessions through periscope-machines, add Survey::resumed and issued ([0e54402](https://github.com/seuros/merkle_machines/commit/0e54402d670ce201fe4d18cf61544276005b87be))

## [0.2.0](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.1.2...merkle_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats, Ruby mirrors the core. No compatibility aliases. requeue returns Result<(), Refusal>; abort returns Aborting; Schema.new raises where the core has no schema.

### Features

* requeue and abort answer their real outcome, Ruby Request carries a Node and drain replaces take_ranges ([445d667](https://github.com/seuros/merkle_machines/commit/445d667f19c51a2bbf225af73d2897420a9a4d9a))

## [0.1.2](https://github.com/seuros/merkle_machines/compare/merkle_machines/v0.1.1...merkle_machines/v0.1.2) (2026-11-13)


### Features

* implement Default for LeafRange and name the drain buffer out ([d6e4c5e](https://github.com/seuros/merkle_machines/commit/d6e4c5ec9b67a705d52dcffea34d3a95fad059e7))

## [0.1.1](https://github.com/seuros/merkle_machines/compare/merkle_machines-v0.1.0...merkle_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([43dd5e9](https://github.com/seuros/merkle_machines/commit/43dd5e92b117d600f3828fb106b9e4fa798f3f5e))
