# Peer Assist
<picture><source media="(prefers-color-scheme: dark)" srcset="overview-dark.svg"><img src="overview-light.svg" alt="One short consent-first MCP session with computer and browser support"></picture>

[简体中文](README.zh-CN.md) · [Complete public source ZIP](Peer-Assist-v0.2.0-public-source-release.zip) · [Actions](../../actions) · [Security and boundaries](SECURITY.md) · MIT

Peer Assist is an experimental **consent-first** local MCP assistance tool for Mac and Windows, featuring a visible desktop console, specifically scoped diagnostics, and a narrow browser handoff. Every action requires the receiving device owner's approval. No cloud account service, unrestricted shell, remote mouse/keyboard, cookie/password collection, public listener, or unattended access is included.

## Download source

The complete audited source tree (44 source/docs/test/build files) is published as a ZIP because direct Git transport is unavailable. Extract the ZIP and read its bilingual instructions. It contains the actual code, test suites, browser extension, and target-native build recipes.

SHA-256: `8ad3ec765fd0201ea9f820f53745d1af5280d77961216cf2e354f63adbf5c865`

## Owner approval
<picture><source media="(prefers-color-scheme: dark)" srcset="consent-dark.svg"><img src="consent-light.svg" alt="Owner's visible confirmation, and a result receipt"></picture>

## Browser handoff
<picture><source media="(prefers-color-scheme: dark)" srcset="browser-dark.svg"><img src="browser-light.svg" alt="Extension locally confirms one preselected page"></picture>

## Verified builds

The Apple Silicon Mac prototype was built locally and tested using a frozen GUI and MCP executable. It is not Apple notarized. Windows x64 packages are built by a standard GitHub Actions runner and uploaded only after source and frozen executable tests pass. If a Windows run is absent or failed, there is no verified Windows binary. Look at the actual run and checksum in Actions. Browser installation and real two-device network compatibility remain unverified. Don't bypass OS protections.
