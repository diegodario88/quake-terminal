## [1.4.2](https://github.com/diegodario88/quake-terminal/compare/v1.4.1...v1.4.2) (2026-12-20)


### Bug Fixes

* re-arm auto hide after the lock screen ([#97](https://github.com/diegodario88/quake-terminal/issues/97)) ([f54ebb5](https://github.com/diegodario88/quake-terminal/commit/f54ebb5868e23ac22e6458bb781da13acd619499)), closes [#71](https://github.com/diegodario88/quake-terminal/issues/71)
* show the terminal on the active workspace and current monitor ([#96](https://github.com/diegodario88/quake-terminal/issues/96)) ([696b293](https://github.com/diegodario88/quake-terminal/commit/696b2933125e2d5f9300ad03aa9eebb0dce2ecbf)), closes [#95](https://github.com/diegodario88/quake-terminal/issues/95) [#43](https://github.com/diegodario88/quake-terminal/issues/43)

## [1.4.1](https://github.com/diegodario88/quake-terminal/compare/v1.4.0...v1.4.1) (2026-10-25)


### Bug Fixes

* cancel pending resize timeout before retrying ([d01df3e](https://github.com/diegodario88/quake-terminal/commit/d01df3e3a601c8663d6be42722e03ba0aab29144))

# [1.4.0](https://github.com/diegodario88/quake-terminal/compare/v1.3.0...v1.4.0) (2026-10-19)


### Bug Fixes

* avoid moving unfocused terminal before hiding ([822c6ff](https://github.com/diegodario88/quake-terminal/commit/822c6ffda8d7af91c768fbb8671f9f83c948f914)), closes [#87](https://github.com/diegodario88/quake-terminal/issues/87)
* clip animation above the terminal ([373de97](https://github.com/diegodario88/quake-terminal/commit/373de97db1f464c4cc6430a3ffb07314e8559d20)), closes [#28](https://github.com/diegodario88/quake-terminal/issues/28)
* show the terminal at its final size on first launch ([b8fa63f](https://github.com/diegodario88/quake-terminal/commit/b8fa63f7cd17419d42a818bc95118262e859f5cd)), closes [#32](https://github.com/diegodario88/quake-terminal/issues/32)
* support GNOME 49 maximize API ([008b26e](https://github.com/diegodario88/quake-terminal/commit/008b26e9f75ef31379603c563d8a4c90830dcaee))
* unmaximize the terminal before resizing it ([1f8f0c3](https://github.com/diegodario88/quake-terminal/commit/1f8f0c3b98906200e43322ed71e55d450c806bc1))


### Features

* hide on toggle without focus ([32c36c6](https://github.com/diegodario88/quake-terminal/commit/32c36c6697884cc4fa527a12bd054293ccd17d01))

# [1.3.0](https://github.com/diegodario88/quake-terminal/compare/v1.2.5...v1.3.0) (2026-10-12)


### Features

* add GNOME 51 to supported versions ([#90](https://github.com/diegodario88/quake-terminal/issues/90)) ([c217e0d](https://github.com/diegodario88/quake-terminal/commit/c217e0d52085db1f755ade2db4ceca361604131a))

## [1.2.5](https://github.com/diegodario88/quake-terminal/compare/v1.2.4...v1.2.5) (2026-07-18)


### Bug Fixes

* recover from missed map signal during startup ([da795d7](https://github.com/diegodario88/quake-terminal/commit/da795d70acefb4a049e701742ed278cc5e5bae09))

## [1.2.4](https://github.com/diegodario88/quake-terminal/compare/v1.2.3...v1.2.4) (2026-06-29)


### Bug Fixes

* EGO-X-004 warning ([2d23f4f](https://github.com/diegodario88/quake-terminal/commit/2d23f4fae287126303af644865acd887b62af563))

## [1.2.3](https://github.com/diegodario88/quake-terminal/compare/v1.2.2...v1.2.3) (2026-06-29)


### Bug Fixes

* **quake-mode:** add fallback timeout for stuck CREATED_ACTOR state ([e60f64c](https://github.com/diegodario88/quake-terminal/commit/e60f64c6b0ffe1d831c077324680bae1ec2121cf))

## [1.2.2](https://github.com/diegodario88/quake-terminal/compare/v1.2.1...v1.2.2) (2026-06-29)


### Bug Fixes

* Ignore wl-clipboard windows to prevent focus stealing ([#58](https://github.com/diegodario88/quake-terminal/issues/58)) ([8888bad](https://github.com/diegodario88/quake-terminal/commit/8888badc1188951c2121e0f12fc159213d845f29))

## [1.2.1](https://github.com/diegodario88/quake-terminal/compare/v1.2.0...v1.2.1) (2026-06-28)


### Bug Fixes

* prevent TypeError when _handleQuakeModeTerminal returns undefined ([08d8e43](https://github.com/diegodario88/quake-terminal/commit/08d8e43494e9ce079ee8f264df7cfbe0610e1ffa))

# [1.2.0](https://github.com/diegodario88/quake-terminal/compare/v1.1.0...v1.2.0) (2026-06-28)


### Features

* add support for relative position display choices ([#83](https://github.com/diegodario88/quake-terminal/issues/83)) ([b82ba80](https://github.com/diegodario88/quake-terminal/commit/b82ba80b2f7091c376521079126659951bf44d67))

# [1.1.0](https://github.com/diegodario88/quake-terminal/compare/v1.0.4...v1.1.0) (2026-03-05)


### Features

* add support for GNOME 50 ([#78](https://github.com/diegodario88/quake-terminal/issues/78)) ([e1285a2](https://github.com/diegodario88/quake-terminal/commit/e1285a2b99c9046ccd7bea99563eac4666fb8c18))


### Reverts

* Revert "fix: skip-taskbar property name for Wayland compat ([#76](https://github.com/diegodario88/quake-terminal/issues/76))" ([e982abc](https://github.com/diegodario88/quake-terminal/commit/e982abc376c781fd8a8df30e03495ff612289031))

## [1.0.5](https://github.com/diegodario88/quake-terminal/compare/v1.0.4...v1.0.5) (2026-02-26)


### Reverts

* Revert "fix: skip-taskbar property name for Wayland compat ([#76](https://github.com/diegodario88/quake-terminal/issues/76))" ([e982abc](https://github.com/diegodario88/quake-terminal/commit/e982abc376c781fd8a8df30e03495ff612289031))

## [1.0.4](https://github.com/diegodario88/quake-terminal/compare/v1.0.3...v1.0.4) (2026-02-25)


### Bug Fixes

* skip-taskbar property name for Wayland compat ([#76](https://github.com/diegodario88/quake-terminal/issues/76)) ([cc00e6d](https://github.com/diegodario88/quake-terminal/commit/cc00e6d5333afca158aa4234b19f5323c318bea1)), closes [#75](https://github.com/diegodario88/quake-terminal/issues/75)

## [1.0.3](https://github.com/diegodario88/quake-terminal/compare/v1.0.2...v1.0.3) (2025-10-06)


### Bug Fixes

* Reduce Vertical Size lower limit to 10 percent ([#67](https://github.com/diegodario88/quake-terminal/issues/67)) ([0f9de40](https://github.com/diegodario88/quake-terminal/commit/0f9de40beafd53b7f65bcc17061e75d7831f8992))

## [1.0.2](https://github.com/diegodario88/quake-terminal/compare/v1.0.1...v1.0.2) (2025-10-02)


### Bug Fixes

* fit terminal to window before showing it ([#65](https://github.com/diegodario88/quake-terminal/issues/65)) ([18fe189](https://github.com/diegodario88/quake-terminal/commit/18fe189d9454f5ca94d4d778977dac7af38c5bb7))

## [1.0.1](https://github.com/diegodario88/quake-terminal/compare/v1.0.0...v1.0.1) (2025-09-27)


### Bug Fixes

* **#59:** clean desktop file exec field ([#64](https://github.com/diegodario88/quake-terminal/issues/64)) ([6ed2caf](https://github.com/diegodario88/quake-terminal/commit/6ed2cafe1fbd2241877905129731807fccdfb615)), closes [#59](https://github.com/diegodario88/quake-terminal/issues/59)

# 1.0.0 (2025-09-20)


### Bug Fixes

* above window ([b6bbf39](https://github.com/diegodario88/quake-terminal/commit/b6bbf392c9ba180fb05147f99ccccd9c245d6517))
* check if categories are null when filtering applications ([#23](https://github.com/diegodario88/quake-terminal/issues/23)) ([065b09e](https://github.com/diegodario88/quake-terminal/commit/065b09ef173fe2422100b14543b5c706f284ac2c))
* compiled schemas missing ([5d21d6c](https://github.com/diegodario88/quake-terminal/commit/5d21d6cdc54de46a9f6474b31a1b689c0363c7a3))
* configure semantic-release to recognize v1.6.9 tag and use v prefix ([7138de3](https://github.com/diegodario88/quake-terminal/commit/7138de31ad2930fcd96f54b2a9bafcacdb44965b))
* disabling/destroying quakemode wheen unlock screen ([f47fdd0](https://github.com/diegodario88/quake-terminal/commit/f47fdd0b75910a906b9d02d4c6c2849c72cd5636))
* errors on kitty terminal startup timeout ([#31](https://github.com/diegodario88/quake-terminal/issues/31)) ([4546d4b](https://github.com/diegodario88/quake-terminal/commit/4546d4b75795255b0a937dac305a5be71e677e13))
* **extension:** update error message in TogglerExtension class ([2800ad8](https://github.com/diegodario88/quake-terminal/commit/2800ad8d5a1e1d75a14afbd9157c1edf8df42b9c))
* kitty terminal not triggering 'size-changed' ([#32](https://github.com/diegodario88/quake-terminal/issues/32)) ([#33](https://github.com/diegodario88/quake-terminal/issues/33)) ([bcbb6c6](https://github.com/diegodario88/quake-terminal/commit/bcbb6c671e56c2bd3801b864bd37bca388bc5a2b))
* **prefs:** Do not try to get an app icon and an ID for org.gnome.Terminal.desktop when it's not available ([#25](https://github.com/diegodario88/quake-terminal/issues/25)) ([7a914f9](https://github.com/diegodario88/quake-terminal/commit/7a914f91fc0d6ca488e21f4e648d4d8dc4b9a0e6))
* **prefs:** fix warning 'gint' is invalid or out of range ([b0c0aaa](https://github.com/diegodario88/quake-terminal/commit/b0c0aaae72e8af1bcfdabb2da2d2161a27b327a8))
* **prefs:** remove key binding restriction ([72727fe](https://github.com/diegodario88/quake-terminal/commit/72727fe37ab0e5f63f185aafae2e535335f134e7))
* prevent multiple quake mode instances ([9448048](https://github.com/diegodario88/quake-terminal/commit/94480487808011e9548f5d2526686c5137505de6))
* **quake-mode:** remove timeout on destroy ([b30a8b9](https://github.com/diegodario88/quake-terminal/commit/b30a8b976a35898c36949bb8ca92e8c5cd7cbbac))
* small fixes and animation ([704c3aa](https://github.com/diegodario88/quake-terminal/commit/704c3aaaf35a9c46368d028b6e84c51d346e389e))


### Features

* **#63:** add semantic-release ([5e2ae31](https://github.com/diegodario88/quake-terminal/commit/5e2ae31e96f51a7e226d9ee47f0a0331765c85a7)), closes [#63](https://github.com/diegodario88/quake-terminal/issues/63)
* Add _terminalWindow property to QuakeMode class ([272fbf2](https://github.com/diegodario88/quake-terminal/commit/272fbf225b9774817dee3bd8e4016e6b1387224f)), closes [#27](https://github.com/diegodario88/quake-terminal/issues/27)
* add "Always On Top" option to Quake Terminal preferences ([0c745dd](https://github.com/diegodario88/quake-terminal/commit/0c745dda7a690bcabe701b90784862b8555009eb))
* Add "Show on the primary Display" and "Show on the current Display" preferences ([#20](https://github.com/diegodario88/quake-terminal/issues/20)) ([1db7a78](https://github.com/diegodario88/quake-terminal/commit/1db7a78fe3e15a69c1dff2b0f36d4bc1439a9741))
* add animation time configuration setting ([3aff941](https://github.com/diegodario88/quake-terminal/commit/3aff941eee192944aab2206a834a68ca0c7dd7c0))
* add better default ([ba26c77](https://github.com/diegodario88/quake-terminal/commit/ba26c770de8727cbbde443380ab83eafc3d1aa8e))
* Add custom terminal arguments per application ([94c36f5](https://github.com/diegodario88/quake-terminal/commit/94c36f56e1cf3370e33dc7b41a70a8348b6998f9)), closes [#30](https://github.com/diegodario88/quake-terminal/issues/30) [#44](https://github.com/diegodario88/quake-terminal/issues/44) [#45](https://github.com/diegodario88/quake-terminal/issues/45)
* add defense code ([6defc09](https://github.com/diegodario88/quake-terminal/commit/6defc0904f050454ebf9515231abaa0ee11fa70f))
* add handling for Quake Mode terminal ([6db4fb5](https://github.com/diegodario88/quake-terminal/commit/6db4fb50d157c39424eb0f478ada7eecdceedd4d))
* add Makefile for extension management ([bfec285](https://github.com/diegodario88/quake-terminal/commit/bfec2856d4adbe168defc246f9c818ce8ed83355))
* add new keyval options to keyvalIsAllowed function ([b302fba](https://github.com/diegodario88/quake-terminal/commit/b302fbacaee43a97c69a9d566a64ab938315e760))
* add new methods and properties to QuakeMode class ([fdf5a3d](https://github.com/diegodario88/quake-terminal/commit/fdf5a3d6035e230b88aa23c267a6a74b5e4a2e4d))
* add null check for terminalWindow in QuakeMode class ([44c8138](https://github.com/diegodario88/quake-terminal/commit/44c8138425ea4d09196ca5516148c88e83e6603f))
* add signal connection management ([6823fa0](https://github.com/diegodario88/quake-terminal/commit/6823fa091ab35f2aae187b9d40eeb3214ed0d0fc))
* add SignalConnector class and on/once functions ([bdb05a6](https://github.com/diegodario88/quake-terminal/commit/bdb05a6db649d1ba43291eb4d0e29189c2a341fa))
* add support for multi-screen ([0fe16be](https://github.com/diegodario88/quake-terminal/commit/0fe16bebf86ef50f023966c9476a10ea1352f785)), closes [#5](https://github.com/diegodario88/quake-terminal/issues/5)
* add taskbar configuration check in QuakeMode ([2328704](https://github.com/diegodario88/quake-terminal/commit/232870408f932029812642c7db6f4ff75d3d99db)), closes [#40](https://github.com/diegodario88/quake-terminal/issues/40)
* add vertical-size setting to Quake Terminal extension ([01d4c2b](https://github.com/diegodario88/quake-terminal/commit/01d4c2b9ac9d9ac66afa0321b31d5eddcf6d2253))
* allow specific single keyval values ([6ff0b1f](https://github.com/diegodario88/quake-terminal/commit/6ff0b1f3aad5435f5893e84e383d04b943b94aa0)), closes [#6](https://github.com/diegodario88/quake-terminal/issues/6)
* animate terminal appearance with opacity ([2eeccd9](https://github.com/diegodario88/quake-terminal/commit/2eeccd918f429533947ae600eefabc97781e68c1))
* display monitor description instead of model in ([8bc14e4](https://github.com/diegodario88/quake-terminal/commit/8bc14e44766fb32c33bc9b4e5e86758b6e2e693e))
* enhance close animation behavior when exiting ([8d7b404](https://github.com/diegodario88/quake-terminal/commit/8d7b404998644e7651d5ab7f597eaebd92b44df3))
* enhance README with new features and installation guide ([ae4f46b](https://github.com/diegodario88/quake-terminal/commit/ae4f46b0399752bca0a3e42b2c4a4b8a7299b5bb))
* fine tuning terminal position and add auto hide option ([6d58fc2](https://github.com/diegodario88/quake-terminal/commit/6d58fc2ffd3323c50ce29d4c57925b9362ebb250)), closes [#7](https://github.com/diegodario88/quake-terminal/issues/7) [#8](https://github.com/diegodario88/quake-terminal/issues/8)
* **GNOME46:** add support ([d5d3598](https://github.com/diegodario88/quake-terminal/commit/d5d3598a13581ebfa95e41f1e969e179d47fcdf1))
* improve feedback ([3890d04](https://github.com/diegodario88/quake-terminal/commit/3890d04d2cd66aae995bd13ddaf76e2f1c0c12ed))
* **metadata:** update description ([a7a5ad4](https://github.com/diegodario88/quake-terminal/commit/a7a5ad44468ba40db665a3fd9ca376ac4d81d404))
* **prefs:** Add option to hide terminal in specific modes ([5d957e3](https://github.com/diegodario88/quake-terminal/commit/5d957e33b037edd8c63286d3976af6532f5a9fc3))
* **prefs:** improve shortcut assign session ([1e57fbd](https://github.com/diegodario88/quake-terminal/commit/1e57fbd495b5311991668f30ccc416bcf7b79c5a))
* refactor quake mode for improved lifecycle management ([09be09f](https://github.com/diegodario88/quake-terminal/commit/09be09f45aeb618f235ee31e797af0110a8c532e))
* Refactor QuakeMode for improved window management ([311e8e4](https://github.com/diegodario88/quake-terminal/commit/311e8e4202d14381dafb9088d21ea8913e13d704)), closes [#42](https://github.com/diegodario88/quake-terminal/issues/42)
* release version 1.6.9 ([2f2d4e3](https://github.com/diegodario88/quake-terminal/commit/2f2d4e35b3d6c6f1f1e3694e246f50f20fb24e9b))
* safe guard and better logging ([a7e12e4](https://github.com/diegodario88/quake-terminal/commit/a7e12e494d61c63c1d6d7cef337d1adadfc422f7))
* update link to Quake Terminal extension ([11f4e68](https://github.com/diegodario88/quake-terminal/commit/11f4e684db11c35a66ca85b566919b1b64fd7ee8))
* update metadata.json for Quake Terminal extension ([f11da57](https://github.com/diegodario88/quake-terminal/commit/f11da5743c32107d43d95e2bfa3d9175741207a3))
* update Quake Mode implementation ([75bcd81](https://github.com/diegodario88/quake-terminal/commit/75bcd81c9fae54b466295aa87d9cb4eb70ef5694))
* update Quake Terminal extension ([4dff3bd](https://github.com/diegodario88/quake-terminal/commit/4dff3bd802a30d2780665a3c573ed00b717658b5))
* update Quake Terminal preferences ([#22](https://github.com/diegodario88/quake-terminal/issues/22)) ([9a93195](https://github.com/diegodario88/quake-terminal/commit/9a93195cca75475dbfe92da99b90ccc7ee6407f1))


### Performance Improvements

* use injected Meta.Display ([9bc8c97](https://github.com/diegodario88/quake-terminal/commit/9bc8c970fc73d177bd066a2b47dc7c27540ff178))

# 1.0.0 (2025-09-20)


### Bug Fixes

* above window ([b6bbf39](https://github.com/diegodario88/quake-terminal/commit/b6bbf392c9ba180fb05147f99ccccd9c245d6517))
* check if categories are null when filtering applications ([#23](https://github.com/diegodario88/quake-terminal/issues/23)) ([065b09e](https://github.com/diegodario88/quake-terminal/commit/065b09ef173fe2422100b14543b5c706f284ac2c))
* compiled schemas missing ([5d21d6c](https://github.com/diegodario88/quake-terminal/commit/5d21d6cdc54de46a9f6474b31a1b689c0363c7a3))
* disabling/destroying quakemode wheen unlock screen ([f47fdd0](https://github.com/diegodario88/quake-terminal/commit/f47fdd0b75910a906b9d02d4c6c2849c72cd5636))
* errors on kitty terminal startup timeout ([#31](https://github.com/diegodario88/quake-terminal/issues/31)) ([4546d4b](https://github.com/diegodario88/quake-terminal/commit/4546d4b75795255b0a937dac305a5be71e677e13))
* **extension:** update error message in TogglerExtension class ([2800ad8](https://github.com/diegodario88/quake-terminal/commit/2800ad8d5a1e1d75a14afbd9157c1edf8df42b9c))
* kitty terminal not triggering 'size-changed' ([#32](https://github.com/diegodario88/quake-terminal/issues/32)) ([#33](https://github.com/diegodario88/quake-terminal/issues/33)) ([bcbb6c6](https://github.com/diegodario88/quake-terminal/commit/bcbb6c671e56c2bd3801b864bd37bca388bc5a2b))
* **prefs:** Do not try to get an app icon and an ID for org.gnome.Terminal.desktop when it's not available ([#25](https://github.com/diegodario88/quake-terminal/issues/25)) ([7a914f9](https://github.com/diegodario88/quake-terminal/commit/7a914f91fc0d6ca488e21f4e648d4d8dc4b9a0e6))
* **prefs:** fix warning 'gint' is invalid or out of range ([b0c0aaa](https://github.com/diegodario88/quake-terminal/commit/b0c0aaae72e8af1bcfdabb2da2d2161a27b327a8))
* **prefs:** remove key binding restriction ([72727fe](https://github.com/diegodario88/quake-terminal/commit/72727fe37ab0e5f63f185aafae2e535335f134e7))
* prevent multiple quake mode instances ([9448048](https://github.com/diegodario88/quake-terminal/commit/94480487808011e9548f5d2526686c5137505de6))
* **quake-mode:** remove timeout on destroy ([b30a8b9](https://github.com/diegodario88/quake-terminal/commit/b30a8b976a35898c36949bb8ca92e8c5cd7cbbac))
* small fixes and animation ([704c3aa](https://github.com/diegodario88/quake-terminal/commit/704c3aaaf35a9c46368d028b6e84c51d346e389e))


### Features

* **#63:** add semantic-release ([5e2ae31](https://github.com/diegodario88/quake-terminal/commit/5e2ae31e96f51a7e226d9ee47f0a0331765c85a7)), closes [#63](https://github.com/diegodario88/quake-terminal/issues/63)
* Add _terminalWindow property to QuakeMode class ([272fbf2](https://github.com/diegodario88/quake-terminal/commit/272fbf225b9774817dee3bd8e4016e6b1387224f)), closes [#27](https://github.com/diegodario88/quake-terminal/issues/27)
* add "Always On Top" option to Quake Terminal preferences ([0c745dd](https://github.com/diegodario88/quake-terminal/commit/0c745dda7a690bcabe701b90784862b8555009eb))
* Add "Show on the primary Display" and "Show on the current Display" preferences ([#20](https://github.com/diegodario88/quake-terminal/issues/20)) ([1db7a78](https://github.com/diegodario88/quake-terminal/commit/1db7a78fe3e15a69c1dff2b0f36d4bc1439a9741))
* add animation time configuration setting ([3aff941](https://github.com/diegodario88/quake-terminal/commit/3aff941eee192944aab2206a834a68ca0c7dd7c0))
* add better default ([ba26c77](https://github.com/diegodario88/quake-terminal/commit/ba26c770de8727cbbde443380ab83eafc3d1aa8e))
* Add custom terminal arguments per application ([94c36f5](https://github.com/diegodario88/quake-terminal/commit/94c36f56e1cf3370e33dc7b41a70a8348b6998f9)), closes [#30](https://github.com/diegodario88/quake-terminal/issues/30) [#44](https://github.com/diegodario88/quake-terminal/issues/44) [#45](https://github.com/diegodario88/quake-terminal/issues/45)
* add defense code ([6defc09](https://github.com/diegodario88/quake-terminal/commit/6defc0904f050454ebf9515231abaa0ee11fa70f))
* add handling for Quake Mode terminal ([6db4fb5](https://github.com/diegodario88/quake-terminal/commit/6db4fb50d157c39424eb0f478ada7eecdceedd4d))
* add Makefile for extension management ([bfec285](https://github.com/diegodario88/quake-terminal/commit/bfec2856d4adbe168defc246f9c818ce8ed83355))
* add new keyval options to keyvalIsAllowed function ([b302fba](https://github.com/diegodario88/quake-terminal/commit/b302fbacaee43a97c69a9d566a64ab938315e760))
* add new methods and properties to QuakeMode class ([fdf5a3d](https://github.com/diegodario88/quake-terminal/commit/fdf5a3d6035e230b88aa23c267a6a74b5e4a2e4d))
* add null check for terminalWindow in QuakeMode class ([44c8138](https://github.com/diegodario88/quake-terminal/commit/44c8138425ea4d09196ca5516148c88e83e6603f))
* add signal connection management ([6823fa0](https://github.com/diegodario88/quake-terminal/commit/6823fa091ab35f2aae187b9d40eeb3214ed0d0fc))
* add SignalConnector class and on/once functions ([bdb05a6](https://github.com/diegodario88/quake-terminal/commit/bdb05a6db649d1ba43291eb4d0e29189c2a341fa))
* add support for multi-screen ([0fe16be](https://github.com/diegodario88/quake-terminal/commit/0fe16bebf86ef50f023966c9476a10ea1352f785)), closes [#5](https://github.com/diegodario88/quake-terminal/issues/5)
* add taskbar configuration check in QuakeMode ([2328704](https://github.com/diegodario88/quake-terminal/commit/232870408f932029812642c7db6f4ff75d3d99db)), closes [#40](https://github.com/diegodario88/quake-terminal/issues/40)
* add vertical-size setting to Quake Terminal extension ([01d4c2b](https://github.com/diegodario88/quake-terminal/commit/01d4c2b9ac9d9ac66afa0321b31d5eddcf6d2253))
* allow specific single keyval values ([6ff0b1f](https://github.com/diegodario88/quake-terminal/commit/6ff0b1f3aad5435f5893e84e383d04b943b94aa0)), closes [#6](https://github.com/diegodario88/quake-terminal/issues/6)
* animate terminal appearance with opacity ([2eeccd9](https://github.com/diegodario88/quake-terminal/commit/2eeccd918f429533947ae600eefabc97781e68c1))
* display monitor description instead of model in ([8bc14e4](https://github.com/diegodario88/quake-terminal/commit/8bc14e44766fb32c33bc9b4e5e86758b6e2e693e))
* enhance close animation behavior when exiting ([8d7b404](https://github.com/diegodario88/quake-terminal/commit/8d7b404998644e7651d5ab7f597eaebd92b44df3))
* enhance README with new features and installation guide ([ae4f46b](https://github.com/diegodario88/quake-terminal/commit/ae4f46b0399752bca0a3e42b2c4a4b8a7299b5bb))
* fine tuning terminal position and add auto hide option ([6d58fc2](https://github.com/diegodario88/quake-terminal/commit/6d58fc2ffd3323c50ce29d4c57925b9362ebb250)), closes [#7](https://github.com/diegodario88/quake-terminal/issues/7) [#8](https://github.com/diegodario88/quake-terminal/issues/8)
* **GNOME46:** add support ([d5d3598](https://github.com/diegodario88/quake-terminal/commit/d5d3598a13581ebfa95e41f1e969e179d47fcdf1))
* improve feedback ([3890d04](https://github.com/diegodario88/quake-terminal/commit/3890d04d2cd66aae995bd13ddaf76e2f1c0c12ed))
* **metadata:** update description ([a7a5ad4](https://github.com/diegodario88/quake-terminal/commit/a7a5ad44468ba40db665a3fd9ca376ac4d81d404))
* **prefs:** Add option to hide terminal in specific modes ([5d957e3](https://github.com/diegodario88/quake-terminal/commit/5d957e33b037edd8c63286d3976af6532f5a9fc3))
* **prefs:** improve shortcut assign session ([1e57fbd](https://github.com/diegodario88/quake-terminal/commit/1e57fbd495b5311991668f30ccc416bcf7b79c5a))
* refactor quake mode for improved lifecycle management ([09be09f](https://github.com/diegodario88/quake-terminal/commit/09be09f45aeb618f235ee31e797af0110a8c532e))
* Refactor QuakeMode for improved window management ([311e8e4](https://github.com/diegodario88/quake-terminal/commit/311e8e4202d14381dafb9088d21ea8913e13d704)), closes [#42](https://github.com/diegodario88/quake-terminal/issues/42)
* release version 1.6.9 ([2f2d4e3](https://github.com/diegodario88/quake-terminal/commit/2f2d4e35b3d6c6f1f1e3694e246f50f20fb24e9b))
* safe guard and better logging ([a7e12e4](https://github.com/diegodario88/quake-terminal/commit/a7e12e494d61c63c1d6d7cef337d1adadfc422f7))
* update link to Quake Terminal extension ([11f4e68](https://github.com/diegodario88/quake-terminal/commit/11f4e684db11c35a66ca85b566919b1b64fd7ee8))
* update metadata.json for Quake Terminal extension ([f11da57](https://github.com/diegodario88/quake-terminal/commit/f11da5743c32107d43d95e2bfa3d9175741207a3))
* update Quake Mode implementation ([75bcd81](https://github.com/diegodario88/quake-terminal/commit/75bcd81c9fae54b466295aa87d9cb4eb70ef5694))
* update Quake Terminal extension ([4dff3bd](https://github.com/diegodario88/quake-terminal/commit/4dff3bd802a30d2780665a3c573ed00b717658b5))
* update Quake Terminal preferences ([#22](https://github.com/diegodario88/quake-terminal/issues/22)) ([9a93195](https://github.com/diegodario88/quake-terminal/commit/9a93195cca75475dbfe92da99b90ccc7ee6407f1))


### Performance Improvements

* use injected Meta.Display ([9bc8c97](https://github.com/diegodario88/quake-terminal/commit/9bc8c970fc73d177bd066a2b47dc7c27540ff178))
