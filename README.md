# Hey, I'm Maxim 👋

📍 **Belgrade, Serbia** · 💼 **Lead iOS & AI Engineer @B2Broker** · 12+ yrs in the Apple ecosystem

> I build latency-sensitive iOS products across **automotive, fintech and trading**, lead engineering teams, ship my own privacy-first macOS apps, and build tools for AI-assisted development.

![Swift](https://img.shields.io/badge/-Swift-FA7343?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/-SwiftUI-0062D3?style=flat-square&logo=swift&logoColor=white)
![Metal](https://img.shields.io/badge/-Metal-000000?style=flat-square&logo=apple&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

## Selected Work

- 📈 **B2Trader** *(@B2Broker)* — Leading iOS for an institutional-grade trading platform with real-time market data and latency-sensitive architecture
- 🚐 **Arrival** — Modularised the iOS codebase into Swift packages; built real-time telemetry pipelines and Protobuf communication over BLE, TCP and UDP
- ⚡ **Charge Cars** — Built the iOS app for a luxury electric Mustang end-to-end: architecture, remote vehicle control (lock, climate, charge) over BLE & REST, custom charging visualizations

## Open Source Contributions

Contributing upstream to the projects I build on; selected merged changes linked below:

- 🍎 **[swift-foundation](https://github.com/swiftlang/swift-foundation)** · `Swift` — Foundation at Apple; fixed [calendar week resolution](https://github.com/swiftlang/swift-foundation/pull/2187) and [repeated-time handling when matching nanoseconds](https://github.com/swiftlang/swift-foundation/pull/2166)
- 🔤 **[ICU](https://github.com/unicode-org/icu)** · `C++` — Unicode and i18n; corrected [week-of-month calculations in ICU4C and ICU4J](https://github.com/unicode-org/icu/pull/4132) and [day-of-year round trips in ICU4J](https://github.com/unicode-org/icu/pull/4215) around the Gregorian calendar cutover
- 🕸️ **[NetBird](https://github.com/netbirdio/netbird)** · `Go` — WireGuard®-based overlay networks with SSO and MFA; fixed [route selection on invalid and partial requests](https://github.com/netbirdio/netbird/pull/7292)
- 🦀 **[borsh-rs](https://github.com/near/borsh-rs)** · `Rust` — The Borsh binary serialization format at NEAR; made [integer snapshots independent of pointer width](https://github.com/near/borsh-rs/pull/382)
- 🎙️ **[Mumble](https://github.com/mumble-voip/mumble)** · `C++` — Low-latency voice chat; added [native Apple Silicon builds to CI](https://github.com/mumble-voip/mumble/pull/7375) and [restored PostgreSQL test coverage on macOS](https://github.com/mumble-voip/mumble/pull/7376)

## Apps on the Mac App Store

Shipped solo under **[uagency.dev](https://uagency.dev)** — on-device by default, no accounts, no tracking.

- 🗓️ **[uNotch](https://apps.apple.com/app/id6786318748?mt=12)** — Calendar with one-tap meeting joins, Pomodoro, timers and clipboard in a swipeable panel; works on Macs with or without a notch
- ✍️ **[uChecker](https://apps.apple.com/app/id6780932473?mt=12)** — Menu-bar proofreading and rephrasing, on-device by default; optional custom model endpoints

I also offer [iOS & macOS app audits and focused fixes](https://uagency.dev/app-audit/) through uAgency.

## AI & Developer Tooling

- 📊 **[QuotaBar](https://github.com/cayde-6/QuotaBar)** — Codex and Claude quota indicators in the menu bar or a floating widget; uses existing CLI credentials without managing login or token refresh
- 💰 **[zenmoney-cli](https://github.com/cayde-6/zenmoney-cli)** — ZenMoney CLI for scripts and AI agents: local SQLite cache, per-currency analytics, budgets and transaction changes with a dry-run preview
- 🖼️ **[CodeCanvas](https://github.com/cayde-6/CodeCanvas)** — Web-only studio for clean code screenshots: window styles, syntax themes, backdrops and one-click PNG export
- 🧱 **[ios-viper-template](https://github.com/cayde-6/ios-viper-template)** — Cookiecutter template for VIPER + SwiftUI + Swift 6 concurrency, with agent instructions and CI builds for every configuration
- 📅 **[icalendar](https://github.com/cayde-6/icalendar)** — Published TypeScript CLI and npm package for CalDAV automation, tested against iCloud with CI and coverage
- 🌈 **[Prism Drift](https://github.com/cayde-6/PrismDrift)** — Procedural macOS screen saver built with SwiftUI and Metal, including a universal `.saver` bundle

<details>
<summary>More Apple platform projects</summary>

- 🌍 **[traduora-localization-script](https://github.com/cayde-6/traduora-localization-script)** — Swift localization automation for iOS projects
- 🌐 **[UDPServer-Client](https://github.com/cayde-6/UDPServer-Client)** — Network.framework example accompanying my [UDP networking article](https://hackernoon.com/building-a-udp-server-and-client-in-swift-with-networkframework)

</details>

## Research

I founded **[Cipher Atelier](https://github.com/Cipher-Atelier/research-index)**, an informal research community studying historical ciphers through source analysis, code and AI-assisted workflows.

- ✉️ **[Anna Tichá postcards](https://github.com/Cipher-Atelier/anna-ticha-cipher-postcards)** — Working readings of encrypted Czech postcards, with separate transcription, literal output and interpretation layers
- 🔑 **[Malsburg, 1637](https://github.com/Cipher-Atelier/malsburg-cipher-letter-1637)** — A proposed reading of a 510-letter cipher block, with reproducible code and documented source uncertainties

The published work includes partial readings and open questions; computational checks and external verification are tracked separately. [Research notes →](https://maxim-egorov.dev/research/)

## Speaking & Writing

**🎤 Speaking**

- **[Why CLI Utilities and Warp Are the Best Format for Communicating with Agents](https://podlodka.io/aicrew)** — Podlodka AI Crew, 2025

**📝 Writing** — recent articles, mostly on [HackerNoon](https://hackernoon.com/u/element):

- [SwiftData, Core Data, or GRDB: Choose by the Queries You Actually Run](https://hackernoon.com/swiftdata-core-data-or-grdb-choose-by-the-queries-you-actually-run) *(Aug 2026)*
- [iOS Data Storage: Classify Your Data Before You Choose a Database](https://hackernoon.com/ios-data-storage-classify-your-data-before-you-choose-a-database) *(Aug 2026)*
- [SwiftUI's @State Is Now a Macro — What It Means for You](https://hackernoon.com/swiftuis-state-is-now-a-macro-what-it-means-for-you) *(Jun 2026)*
- [SwiftUI Performance Is Not About Views. It Is About Diffing](https://hackernoon.com/swiftui-performance-is-not-about-views-it-is-about-diffing) *(May 2026)*

[All writing →](https://maxim-egorov.dev/writing/) · [HackerNoon →](https://hackernoon.com/u/element)

## Connect

[![Website](https://img.shields.io/badge/-maxim--egorov.dev-007AFF?style=flat-square&logo=safari&logoColor=white)](https://maxim-egorov.dev)
[![uAgency](https://img.shields.io/badge/-uagency.dev-5B5BD6?style=flat-square&logo=apple&logoColor=white)](https://uagency.dev)
[![LinkedIn](https://img.shields.io/badge/-Maxim_Egorov-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maxim-egorov-ios/)
[![Telegram](https://img.shields.io/badge/-@max1m__egorov-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/max1m_egorov)
[![Email](https://img.shields.io/badge/-maxim.egorov.dev@gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:maxim.egorov.dev@gmail.com)
[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/cayde-6)
