# NojBand

A practice and band app for every instrument, for your Mac.

## [⬇︎ Download NojBand](https://github.com/jonathanboparai/NojBand-releases/releases/latest)

Needs macOS 15 Sequoia or later, on a Mac with Apple silicon or Intel. Current version: **2.0.2**.

## Install

1. Open the downloaded `NojBand-….dmg` and drag NojBand into Applications.
2. Open NojBand from Applications. NojBand isn't notarized by Apple yet, so macOS says it can't check it; press **Done**.
3. Open **System Settings › Privacy & Security**, scroll down, press **Open Anyway** next to NojBand, and confirm. From then on it opens normally and updates itself.

## If macOS won't open NojBand

NojBand isn't notarized by Apple yet, so on some Macs macOS says the app is "damaged" or "can't be opened", and "Open Anyway" doesn't appear. The app is fine: macOS puts a quarantine tag on everything downloaded from the internet, and it is that tag it objects to. You can remove the tag from NojBand alone. Open **Terminal** (Applications › Utilities), paste this line, press Return, then open NojBand again:

```
xattr -dr com.apple.quarantine /Applications/NojBand.app
```

This changes only NojBand: it removes the "downloaded from the internet" tag from that one app. Gatekeeper, macOS's protection for every other app, stays on. If you haven't moved NojBand to Applications yet, drag it there first.

## Updating

NojBand checks for updates itself (NojBand › Check for Updates…). You can also open the newest DMG and drag NojBand over the old one; your Rigs, Sounds, songs and takes stay.

## Sound packs

NojBand downloads its piano and drum kit samples itself, only when you ask (Settings › Sounds). The files are on the [Sound Packs release](https://github.com/jonathanboparai/NojBand-releases/releases/tag/soundpacks-1) with their licenses and credits.

- **Grand Piano:** Salamander Grand Piano V3 by Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Converted to 16-bit FLAC; hammer, string-resonance and pedal-noise samples left out.
- **Drum Kit:** MuldjordKit by Lars Muldjord and the [DrumGizmo](https://drumgizmo.org) team, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Microphones mixed to stereo and converted to 16-bit FLAC.
