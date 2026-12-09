# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.4.0...moverox-sui-v0.5.0)

### ⛰️ Features

- *(deps)* [**breaking**] Update sui-sdk-types requirement from 0.4.0 to 0.5.0 ([#116](https://github.com/0xangelo/moverox/pull/116)) - ([9283878](https://github.com/0xangelo/moverox/commit/9283878192a9a323f4346bd92e4f9545861f8dad))
- *(deps)* Update public-api requirement from 0.51 to 0.53 - ([f88247e](https://github.com/0xangelo/moverox/commit/f88247e6c6c76df7823d43ad7d6940fdb90230a4))

### 🧪 Testing

- *(api)* Refresh public-api snapshots - ([34b23e5](https://github.com/0xangelo/moverox/commit/34b23e59dba365e0f56c8630dcffa6c5a2531149))


## [0.4.0](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.3.2...moverox-sui-v0.4.0)

### ⛰️ Features

- *(deps)* [**breaking**] Update sui-sdk-types requirement from 0.3.1 to 0.4.0 ([#114](https://github.com/0xangelo/moverox/pull/114)) - ([19335cd](https://github.com/0xangelo/moverox/commit/19335cdf25c58980e2e0d5b77b552167098a53bf))


## [0.3.2](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.3.1...moverox-sui-v0.3.2)

### ⛰️ Features

- *(deps)* Update sealed requirement from 0.6 to 0.7 ([#110](https://github.com/0xangelo/moverox/pull/110)) - ([3565c79](https://github.com/0xangelo/moverox/commit/3565c79ff6f8fd68098e457b12c92075d6b6a050))


## [0.3.1](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.3.0...moverox-sui-v0.3.1)

### ⚙️ Miscellaneous Tasks

- Updated the following local packages: moverox-build - ([0000000](https://github.com/0xangelo/moverox/commit/0000000))


## [0.3.0](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.2.2...moverox-sui-v0.3.0)

### ⛰️ Features

- *(moverox-sui)* [**breaking**] Update sui-sdk-types requirement from 0.2.2 to 0.3.1 ([#99](https://github.com/0xangelo/moverox/pull/99)) - ([a87891b](https://github.com/0xangelo/moverox/commit/a87891bbac42847d8f4c5120663863f7e03e19a6))


## [0.2.2](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.2.1...moverox-sui-v0.2.2)

### ⚙️ Miscellaneous Tasks

- Updated the following local packages: moverox-build - ([0000000](https://github.com/0xangelo/moverox/commit/0000000))


## [0.2.1](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.2.0...moverox-sui-v0.2.1)

### ⚙️ Miscellaneous Tasks

- Updated the following local packages: moverox-build, moverox - ([0000000](https://github.com/0xangelo/moverox/commit/0000000))


## [0.2.0](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.1.2...moverox-sui-v0.2.0)

### 🐛 Bug Fixes

- *(moverox-build)* Find Move files recursively - ([126edbc](https://github.com/0xangelo/moverox/commit/126edbc70a8f08969b35f31f331d5201b12063ed))

### ⚙️ Miscellaneous Tasks

- *(move)* Update Sui framework and Deepbook - ([ea45e66](https://github.com/0xangelo/moverox/commit/ea45e66803a3be9ffe9c2e5d501552826d3b4114))
- *(moverox-build)* Release v0.2.0 - ([48594e3](https://github.com/0xangelo/moverox/commit/48594e30dfbd2456ae1e2517e6c938a9fe360370))


## [0.1.2](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.1.1...moverox-sui-v0.1.2)

### 🧪 Testing

- Include all features in `public-api.rs` - ([729a874](https://github.com/0xangelo/moverox/commit/729a87438b8efb5ec3f58e2b77f8a81e71e40e75))


## [0.1.1](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.1.0...moverox-sui-v0.1.1)

### ⚙️ Miscellaneous Tasks

- Updated the following local packages: moverox, moverox-build - ([0000000](https://github.com/0xangelo/moverox/commit/0000000))


## [0.1.0](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.0.5...moverox-sui-v0.1.0)

### ⛰️ Features

- *(moverox-traits)* [**breaking**] New methods for `MoveTypeTag` and `MoveDatatypeTag` - ([473030f](https://github.com/0xangelo/moverox/commit/473030f260288eab8d37ee880eabc0b01f87cd30))

### 🚜 Refactor

- *(moverox-traits)* [**breaking**] Update `MoveDatatypeTag::type_params` - ([8c5bbcf](https://github.com/0xangelo/moverox/commit/8c5bbcf56dec88754e68fa85b5df5d8066a02cd1))
- *(moverox-traits)* Remove unused deps with `cargo-machete` ([#26](https://github.com/0xangelo/moverox/pull/26)) - ([f4828b8](https://github.com/0xangelo/moverox/commit/f4828b847ea627600adbdce94bc932527610ec43))
- Enable `feature(doc_cfg)` only on nightly - ([bef4127](https://github.com/0xangelo/moverox/commit/bef4127d13442f4ad1d709a40d6bb91764976468))


## [0.0.5](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.0.4...moverox-sui-v0.0.5)

### ⚙️ Miscellaneous Tasks

- Updated the following local packages: moverox-build - ([0000000](https://github.com/0xangelo/moverox/commit/0000000))


## [0.0.4](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.0.3...moverox-sui-v0.0.4)

### ⚙️ Miscellaneous Tasks

- Updated the following local packages: moverox-build - ([0000000](https://github.com/0xangelo/moverox/commit/0000000))


## [0.0.2](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.0.1...moverox-sui-v0.0.2)

### 📚 Documentation

- Tell docs.rs to build with all features and untable options - ([4e6596d](https://github.com/0xangelo/moverox/commit/4e6596d5e830a3d07fa0649b5da46726231718b1))


## [0.0.1](https://github.com/0xangelo/moverox/compare/moverox-sui-v0.0.0...moverox-sui-v0.0.1)

### ⛰️ Features

- *(moverox-sui)* `sui-sdk` feature with `Compat` trait - ([672f146](https://github.com/0xangelo/moverox/commit/672f146b8092aa3576a836edc7678517dcdc96fc))

### 📚 Documentation

- *(moverox-sui)* Crate-level update - ([695cfe8](https://github.com/0xangelo/moverox/commit/695cfe803812a387421c698dba3823e9f118dd94))

### 🧪 Testing

- *(crates)* Snapshot public API - ([45a3b8e](https://github.com/0xangelo/moverox/commit/45a3b8e11ce76e14498965af61e457a1b80663fb))

### ⚙️ Miscellaneous Tasks

- Init workspace - ([f5f4804](https://github.com/0xangelo/moverox/commit/f5f4804fe2dde0a7ab6e00fc3227d7fcd33a44e5))

