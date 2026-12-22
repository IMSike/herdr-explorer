# Changelog

## [2.0.0](https://github.com/IMSike/herdr-explorer/compare/v1.2.0...v2.0.0) (2026-12-22)


### ⚠ BREAKING CHANGES

* the plugin needs its binary in `bin/`, fetched by the manifest's build step for Linux and macOS (x86_64, arm64) and Windows; elsewhere, build it with `scripts/dev-build.sh`. git features need git 2.31 or later (an older git counts as missing).
* partial staging, diff scopes, notes and source control in tabs for 0.8.0 ([#27](https://github.com/IMSike/herdr-explorer/issues/27))

### Features

* add herdr file explorer plugin ([32b778e](https://github.com/IMSike/herdr-explorer/commit/32b778ece12dbad3e66fb6f541faf88cdf6f4a31))
* add preview, search, source control and editor panes ([#1](https://github.com/IMSike/herdr-explorer/issues/1)) ([22b3b5e](https://github.com/IMSike/herdr-explorer/commit/22b3b5e89453aec4f8902d7e3a59ed27c70f28c7))
* add review notes, preview tabs, in-place editing and git operations ([#21](https://github.com/IMSike/herdr-explorer/issues/21)) ([ae86c03](https://github.com/IMSike/herdr-explorer/commit/ae86c034150654403246365a736742c5274a1c6f))
* add scrollbars to every pane ([#8](https://github.com/IMSike/herdr-explorer/issues/8)) ([5349d7b](https://github.com/IMSike/herdr-explorer/commit/5349d7ba2479d95c36ca8b339fb4fe789b8195b4))
* add VS Code icon themes ([#4](https://github.com/IMSike/herdr-explorer/issues/4)) ([28002cd](https://github.com/IMSike/herdr-explorer/commit/28002cd7cda50438818fdc3376c2fe61fcacbd37))
* partial staging, diff scopes, notes and source control in tabs for 0.8.0 ([#27](https://github.com/IMSike/herdr-explorer/issues/27)) ([1962de8](https://github.com/IMSike/herdr-explorer/commit/1962de8a3874d8ed703c67caede89d7d70af7605))
* preview text selection and in-explorer updates ([#7](https://github.com/IMSike/herdr-explorer/issues/7)) ([38cd442](https://github.com/IMSike/herdr-explorer/commit/38cd442806b253a4466944b291fbf51699ec5db0))
* redesign the explorer, source control and shared UI ([#19](https://github.com/IMSike/herdr-explorer/issues/19)) ([9246528](https://github.com/IMSike/herdr-explorer/commit/92465287ff2f495a64cd71148a51204b54668d6a))
* report a pane token so other plugins can recognise the explorer's panes ([#34](https://github.com/IMSike/herdr-explorer/issues/34)) ([fd4ad73](https://github.com/IMSike/herdr-explorer/commit/fd4ad73620629c6463dd5f9b5a130ac47a808f0b))
* reveal a folder in the tab's explorer with peek ([#43](https://github.com/IMSike/herdr-explorer/issues/43)) ([3d5ec2b](https://github.com/IMSike/herdr-explorer/commit/3d5ec2b0b5f9e1e944a74deb632b0bcd6c18c40b))
* rewrite the plugin in Rust ([#29](https://github.com/IMSike/herdr-explorer/issues/29)) ([60f48e2](https://github.com/IMSike/herdr-explorer/commit/60f48e262ac173cf5f2666db484d7843a6a21239))
* **scm:** continue or abort ongoing operations, plus Windows fixes ([#2](https://github.com/IMSike/herdr-explorer/issues/2)) ([678465e](https://github.com/IMSike/herdr-explorer/commit/678465ef9a53bbca448c0340a36f6d64a96c6db1))
* setting to not open the explorer in new tabs ([#6](https://github.com/IMSike/herdr-explorer/issues/6)) ([998a4ca](https://github.com/IMSike/herdr-explorer/commit/998a4ca97d0206e4ea8225556ba3ee7b1368547c))
* support installing from the herdr plugin index ([#12](https://github.com/IMSike/herdr-explorer/issues/12)) ([f67c74d](https://github.com/IMSike/herdr-explorer/commit/f67c74dcfb98ea414cd5dcc6c18d9d497baf9170))


### Fixes

* address Linux test findings and split the docs ([#15](https://github.com/IMSike/herdr-explorer/issues/15)) ([787ff21](https://github.com/IMSike/herdr-explorer/commit/787ff21a63769c13afbb91ec9dab469e1685316b))
* **diff:** saturate line numbers of a hunk starting past i64 ([#37](https://github.com/IMSike/herdr-explorer/issues/37)) ([4cbe14b](https://github.com/IMSike/herdr-explorer/commit/4cbe14b92e3e9f0428af95eeb3df4b42b1d30e9b))
* **fetch-bin:** hash with .NET, not Get-FileHash, missing when herdr starts from pwsh ([#32](https://github.com/IMSike/herdr-explorer/issues/32)) ([ad41ad3](https://github.com/IMSike/herdr-explorer/commit/ad41ad37dd1da9212de2d8cd7c069caf68c736fb))
* harden 0.7.0 after its code review ([#23](https://github.com/IMSike/herdr-explorer/issues/23)) ([661344d](https://github.com/IMSike/herdr-explorer/commit/661344d6f462c65e35107ec04dfbec7557d5467d))
* **herdr-preview:** resolve the peek binary path with a python one-liner ([#36](https://github.com/IMSike/herdr-explorer/issues/36)) ([ee92356](https://github.com/IMSike/herdr-explorer/commit/ee923565854ffa0fe8a8421adad26625e67dc3ac))
* keep the explorer's width when a pane is stacked in its column ([#31](https://github.com/IMSike/herdr-explorer/issues/31)) ([44feb40](https://github.com/IMSike/herdr-explorer/commit/44feb406e4f56b60a2912fecdd5ace23b0c1501c))
* kill the pane token report at exit and read its setting as the view shows it ([#39](https://github.com/IMSike/herdr-explorer/issues/39)) ([1c6291b](https://github.com/IMSike/herdr-explorer/commit/1c6291b60d2d2c79c1673f4e186b97daab8722db))
* make icon theme loading more robust ([#5](https://github.com/IMSike/herdr-explorer/issues/5)) ([1f2f5e8](https://github.com/IMSike/herdr-explorer/commit/1f2f5e81b70d13bfe049b960c04f503a621dc920))
* never close a pane the user renamed with one of the plugin's labels ([#33](https://github.com/IMSike/herdr-explorer/issues/33)) ([2526323](https://github.com/IMSike/herdr-explorer/commit/25263234a219fe1490c6ab58bb48b2abb3b8de83))
* restart panes through a launcher instead of stacking processes ([#10](https://github.com/IMSike/herdr-explorer/issues/10)) ([b7ca078](https://github.com/IMSike/herdr-explorer/commit/b7ca078d73bf8b0e09a19778bad5d0c02813f7d5))
* **viewed:** hash a file again when it changed within 2 s of its last hash ([#28](https://github.com/IMSike/herdr-explorer/issues/28)) ([d3a873e](https://github.com/IMSike/herdr-explorer/commit/d3a873ecb1a4237f2535e3392707fcc8dcb7a189))


### Documentation

* add README ([94808c2](https://github.com/IMSike/herdr-explorer/commit/94808c25bbf136c87d8093b8f234496385e611eb))

## [1.2.0](https://github.com/gcaudan/herdr-explorer/compare/v1.1.0...v1.2.0) (2026-12-20)


### Features

* reveal a folder in the tab's explorer with peek ([#43](https://github.com/gcaudan/herdr-explorer/issues/43)) ([3d5ec2b](https://github.com/gcaudan/herdr-explorer/commit/3d5ec2b0b5f9e1e944a74deb632b0bcd6c18c40b))

## [1.1.0](https://github.com/gcaudan/herdr-explorer/compare/v1.0.1...v1.1.0) (2026-11-04)


### Features

* report a pane token so other plugins can recognise the explorer's panes ([#34](https://github.com/gcaudan/herdr-explorer/issues/34)) ([fd4ad73](https://github.com/gcaudan/herdr-explorer/commit/fd4ad73620629c6463dd5f9b5a130ac47a808f0b))


### Fixes

* kill the pane token report at exit and read its setting as the view shows it ([#39](https://github.com/gcaudan/herdr-explorer/issues/39)) ([1c6291b](https://github.com/gcaudan/herdr-explorer/commit/1c6291b60d2d2c79c1673f4e186b97daab8722db))

## [1.0.1](https://github.com/gcaudan/herdr-explorer/compare/v1.0.0...v1.0.1) (2026-11-03)


### Fixes

* **diff:** saturate line numbers of a hunk starting past i64 ([#37](https://github.com/gcaudan/herdr-explorer/issues/37)) ([4cbe14b](https://github.com/gcaudan/herdr-explorer/commit/4cbe14b92e3e9f0428af95eeb3df4b42b1d30e9b))
* **fetch-bin:** hash with .NET, not Get-FileHash, missing when herdr starts from pwsh ([#32](https://github.com/gcaudan/herdr-explorer/issues/32)) ([ad41ad3](https://github.com/gcaudan/herdr-explorer/commit/ad41ad37dd1da9212de2d8cd7c069caf68c736fb))
* **herdr-preview:** resolve the peek binary path with a python one-liner ([#36](https://github.com/gcaudan/herdr-explorer/issues/36)) ([ee92356](https://github.com/gcaudan/herdr-explorer/commit/ee923565854ffa0fe8a8421adad26625e67dc3ac))
* keep the explorer's width when a pane is stacked in its column ([#31](https://github.com/gcaudan/herdr-explorer/issues/31)) ([44feb40](https://github.com/gcaudan/herdr-explorer/commit/44feb406e4f56b60a2912fecdd5ace23b0c1501c))
* never close a pane the user renamed with one of the plugin's labels ([#33](https://github.com/gcaudan/herdr-explorer/issues/33)) ([2526323](https://github.com/gcaudan/herdr-explorer/commit/25263234a219fe1490c6ab58bb48b2abb3b8de83))

## [1.0.0](https://github.com/gcaudan/herdr-explorer/compare/v0.8.0...v1.0.0) (2026-10-31)


### ⚠ BREAKING CHANGES

* the plugin needs its binary in `bin/`, fetched by the manifest's build step for Linux and macOS (x86_64, arm64) and Windows; elsewhere, build it with `scripts/dev-build.sh`. git features need git 2.31 or later (an older git counts as missing).

### Features

* rewrite the plugin in Rust ([#29](https://github.com/gcaudan/herdr-explorer/issues/29)) ([60f48e2](https://github.com/gcaudan/herdr-explorer/commit/60f48e262ac173cf5f2666db484d7843a6a21239))

## [0.8.0](https://github.com/gcaudan/herdr-explorer/compare/v0.7.1...v0.8.0) (2026-10-25)


### ⚠ BREAKING CHANGES

* partial staging, diff scopes, notes and source control in tabs for 0.8.0 ([#27](https://github.com/gcaudan/herdr-explorer/issues/27))

### Features

* partial staging, diff scopes, notes and source control in tabs for 0.8.0 ([#27](https://github.com/gcaudan/herdr-explorer/issues/27)) ([1962de8](https://github.com/gcaudan/herdr-explorer/commit/1962de8a3874d8ed703c67caede89d7d70af7605))


### Fixes

* **viewed:** hash a file again when it changed within 2 s of its last hash ([#28](https://github.com/gcaudan/herdr-explorer/issues/28)) ([d3a873e](https://github.com/gcaudan/herdr-explorer/commit/d3a873ecb1a4237f2535e3392707fcc8dcb7a189))

## [0.7.1](https://github.com/gcaudan/herdr-explorer/compare/v0.7.0...v0.7.1) (2026-10-21)


### Fixes

* harden 0.7.0 after its code review ([#23](https://github.com/gcaudan/herdr-explorer/issues/23)) ([8d75725](https://github.com/gcaudan/herdr-explorer/commit/8d757250eb0f81372194af7588abf37ae8f2fb94))

## [0.7.0](https://github.com/gcaudan/herdr-explorer/compare/v0.6.0...v0.7.0) (2026-10-21)


### Features

* add review notes, preview tabs, in-place editing and git operations ([#21](https://github.com/gcaudan/herdr-explorer/issues/21)) ([fcbc8ff](https://github.com/gcaudan/herdr-explorer/commit/fcbc8ff0d9cd8c92b2c1a3e848c60c51e2698123))

## [0.6.0](https://github.com/gcaudan/herdr-explorer/compare/v0.5.1...v0.6.0) (2026-10-16)


### Features

* redesign the explorer, source control and shared UI ([#19](https://github.com/gcaudan/herdr-explorer/issues/19)) ([8d6db93](https://github.com/gcaudan/herdr-explorer/commit/8d6db934b4c5cb47c5ffc88059ec7159ceef091f))

## [0.5.1](https://github.com/gcaudan/herdr-explorer/compare/v0.5.0...v0.5.1) (2026-10-14)


### Fixes

* address Linux test findings and split the docs ([#15](https://github.com/gcaudan/herdr-explorer/issues/15)) ([3403ef1](https://github.com/gcaudan/herdr-explorer/commit/3403ef13f0633c70686586e051966168a8e8ae17))

## [0.5.0](https://github.com/gcaudan/herdr-explorer/compare/v0.4.1...v0.5.0) (2026-10-14)


### Features

* support installing from the herdr plugin index ([#12](https://github.com/gcaudan/herdr-explorer/issues/12)) ([b66f61b](https://github.com/gcaudan/herdr-explorer/commit/b66f61b5a72d337cc749c56e14494e3f51dc018d))
