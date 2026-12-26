# Kuro

**Kuro (黒, "black") is an open-source ad blocker that runs on your device and works across apps, not just inside one browser.**

It blocks what it can. Where an ad can't be blocked, it mutes it and taps "Skip" as soon as that's possible.

> **Status:** early work in progress. The first version is a proof of concept for the YouTube app on Android, and it isn't ready for everyday use yet.

## Repositories

| Repository | What it is |
|---|---|
| [kuro-android](https://github.com/kuro-adblock/kuro-android) | The Android app, written in Kotlin |
| [kuro-rules](https://github.com/kuro-adblock/kuro-rules) | The shared rules that tell Kuro where apps show ads and skip buttons |

## Principles

- **On-device.** The Android app has no internet permission.
- **Rules, not hard-coded hacks.** App-specific knowledge lives in kuro-rules, so support for more apps can be added over time.
- **Open source.** The app is GPL-3.0-or-later and the rules are CC0.

## Roadmap

- [ ] Android: mute and skip ads in the YouTube app
- [ ] Android: more apps, and DNS-level ad blocking
- [ ] Shared core in Rust
- [ ] Browser extension
- [ ] Desktop: Windows, Linux and macOS
