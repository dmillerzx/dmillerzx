I maintain **native ARM64 Android ports** (static recompilations & decompilations) and **zero-touch handheld provisioning tools** verified on **Retroid Pocket 5** (Snapdragon 865 / Adreno 650, Android 13, 1080p 60 FPS).

[![Android 13](https://img.shields.io/badge/Android-ARM64-3DDC84?logo=android&logoColor=white)](https://github.com/dmillerzx/handheld-antigravity-toolkit)
[![SoC](https://img.shields.io/badge/Snapdragon_865-Adreno_650-E02F44)](https://github.com/dmillerzx/handheld-antigravity-toolkit)
[![Obtainium](https://img.shields.io/badge/Obtainium-Auto_Updates-6A5ACD)](https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-dmillerzx-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/dmillerzx)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-dmillerzx-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/dmillerzx)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-dmillerzx-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dmillerzx)

> [!NOTE]
> **Verified Target:** Retroid Pocket 5 (Snapdragon 865 / Adreno 650 / Android 13). All APKs target `arm64-v8a` and are compatible with similar ARM64 Android 11–14 gaming handhelds (Odin 2, RP4 Pro, AyaNeo Pocket, etc.).

### Why These Forks?
- **Hardware-Verified Handheld Builds:** Tuned for Vulkan & Adreno 650 stability on real Retroid Pocket 5 hardware, not just CI compile checks.
- **Obtainium-Ready Releases:** Signed, source-only APKs with `.sha256` checksums and zero bundled game assets.
- **Active QoL & Maintenance:** In-app HD texture pack downloads, Edit Controls & per-pad profiles, Turnip driver loaders, dual-screen maps, and save sync.

| Hardware Class | Status |
| :--- | :--- |
| **Snapdragon 865 / Adreno 650** (Retroid Pocket 5) | **Primary target — verified 1080p 60 FPS** |
| **Snapdragon 8 Gen 2 / Dimensity / RP4 Pro / Odin 2** | Compatible (`arm64-v8a`, Android 11–14) |
| **Mali / PowerVR** (Exynos, Pixel Tensor, etc.) | Community-tested with active crash-report tracking |

---

## RP5 3-Step Quick Start

1. **Install [Obtainium](https://github.com/ImranR98/Obtainium/releases/latest)** (`app-arm64-v8a-release.apk`) on your handheld.
2. **Import [`obtainium-emulation-pack-latest.json`](https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest)** to track all 34 emulators, frontends, and native Android ports automatically.
3. **Provision & stage assets** using [handheld-antigravity-toolkit](https://github.com/dmillerzx/handheld-antigravity-toolkit) and your own legally dumped game files.

---

## Native Android Ports

All ports ship **source-only APKs** (bring your own legally obtained game files/ROMs) with physical controller support, 16:9 widescreen, and Obtainium-compatible GitHub Releases:

| Game | Platform | Renderer | Highlights | Repository | Latest Release & Downloads |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OutRun 2006: Coast 2 Coast** | PC / Arcade | SDL2 + Vulkan | 1080p 60 FPS, in-app HD packs, Edit Controls & per-pad profiles, moveable touch & haptics | [dmillerzx/outrun2-decomp](https://github.com/dmillerzx/outrun2-decomp) | [![Release](https://img.shields.io/github/v/release/dmillerzx/outrun2-decomp?label=APK)](https://github.com/dmillerzx/outrun2-decomp/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/outrun2-decomp/total?label=dl&color=blue)](https://github.com/dmillerzx/outrun2-decomp/releases) |
| **Castlevania: Symphony of the Night Ultimate** | PlayStation (PS1) | OpenGL ES 3.0 | Ultimate v1.5, 16:9 widescreen, dual-screen map, 2x XP/Drop QoL | [dmillerzx/SymphonyRecomp-Ultimate-Android](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android) | [![Release](https://img.shields.io/github/v/release/dmillerzx/SymphonyRecomp-Ultimate-Android?label=APK)](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/SymphonyRecomp-Ultimate-Android/total?label=dl&color=blue)](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases) |
| **Diddy Kong Racing Recompiled (DKR-R)** | Nintendo 64 | RT64 Vulkan | 1080p 60 FPS, Track Lab, rollback netplay | [dmillerzx/DKR-R](https://github.com/dmillerzx/DKR-R) | [![Release](https://img.shields.io/github/v/release/dmillerzx/DKR-R?label=APK)](https://github.com/dmillerzx/DKR-R/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/DKR-R/total?label=dl&color=blue)](https://github.com/dmillerzx/DKR-R/releases) |
| **Banjo-Kazooie Recompiled** | Nintendo 64 | RT64 Vulkan + AdrenoTools | 16:9 widescreen, Turnip loader, dual-trigger crouch | [dmillerzx/BanjoRecomp-Android](https://github.com/dmillerzx/BanjoRecomp-Android) | [![Release](https://img.shields.io/github/v/release/dmillerzx/BanjoRecomp-Android?label=APK)](https://github.com/dmillerzx/BanjoRecomp-Android/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/BanjoRecomp-Android/total?label=dl&color=blue)](https://github.com/dmillerzx/BanjoRecomp-Android/releases) |
| **SSX 3** | Original Xbox | Vulkan / GLES | 1080p 60 FPS, Vulkan `AHardwareBuffer` zero-copy, touch & controller | [dmillerzx/SSX3RecompAndroid](https://github.com/dmillerzx/SSX3RecompAndroid) | [![Release](https://img.shields.io/github/v/release/dmillerzx/SSX3RecompAndroid?label=APK)](https://github.com/dmillerzx/SSX3RecompAndroid/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/SSX3RecompAndroid/total?label=dl&color=blue)](https://github.com/dmillerzx/SSX3RecompAndroid/releases) |
| **TimeSplitters Collection (TS2 & Future Perfect)** *(Very Early Alpha)* | Original Xbox | Vulkan (`xboxrecomp`) | Developer preview (shell APK, PC cross-compile required); 1080p 60 FPS on RP5 | [dmillerzx/timesplitters-collection](https://github.com/dmillerzx/timesplitters-collection) | [![Release](https://img.shields.io/github/v/release/dmillerzx/timesplitters-collection?include_prereleases&label=Alpha&color=orange)](https://github.com/dmillerzx/timesplitters-collection/releases) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/timesplitters-collection/total?label=dl&color=blue)](https://github.com/dmillerzx/timesplitters-collection/releases) |
| **DriftDroid (Mario Kart Wii & Deluxe X.5)** *(In Development)* | Nintendo Wii | Native ARM64 (`Wiicompiled`) | Focused on **Mario Kart Wii Deluxe X.5** support: native PowerPC-to-ARM64 static recomp, Pulsar/Kamek patch pipeline, touch/motion controls | [dmillerzx/driftdroid](https://github.com/dmillerzx/driftdroid) | [![Source](https://img.shields.io/badge/Source-Active_Dev-orange)](https://github.com/dmillerzx/driftdroid) |

---

## Handheld Tooling & Recompilers

- **[handheld-antigravity-toolkit](https://github.com/dmillerzx/handheld-antigravity-toolkit)** — Zero-touch ADB provisioning, configuration snapshotting, save synchronization, emulator tuning, and a master [Obtainium manifest](https://github.com/dmillerzx/handheld-antigravity-toolkit/blob/main/configs/rp5_master_obtainium.json) for Retroid Pocket 5.
- **[Obtainium-Emulation-Pack](https://github.com/dmillerzx/Obtainium-Emulation-Pack)** — Curated 34-app Obtainium emulation & native port import pack for automatic APK updates.
- **[RecompOne](https://github.com/dmillerzx/RecompOne)** — PSX static recompiler and runtime powering PS1 native port work.
- **[xboxrecomp](https://github.com/dmillerzx/xboxrecomp)** — Original Xbox static recompiler turning Xbox binaries into native executables.
- **[Wiicompiled](https://github.com/dmillerzx/Wiicompiled)** — Wii static recompiler translating Mario Kart Wii and **Deluxe X.5** (Pulsar/Kamek) PowerPC code into native ARM64/desktop executables.

---

## Credits

All native ports build on the work of upstream decompilation, recompilation, and renderer authors, including:
- **Upstream Projects**: [ThatGuyMcd](https://github.com/ThatGuyMcd), [AurelioB](https://github.com/AurelioB), [sergiomanzur/SymphonyRecomp](https://github.com/sergiomanzur/SymphonyRecomp), [renanbianchi/sotn-ultimate](https://github.com/renanbianchi/sotn-ultimate), [N64Recomp](https://github.com/N64Recomp/N64Recomp), [RT64](https://github.com/rt64/rt64), RecompOne, [patchzyy/Wiicompiled](https://github.com/patchzyy/Wiicompiled), and [bylaws/libadrenotools](https://github.com/bylaws/libadrenotools).

---

## Quick FAQ

- **Where do I get game data?** All repositories and APKs are strictly **source-only** (bring your own legally dumped PC files or console ROMs/disc images).
- **How do I stay updated?** Import [obtainium-emulation-pack-latest.json](https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest) into [Obtainium](https://github.com/ImranR98/Obtainium) for automatic APK update notifications straight from GitHub Releases.
- **Found a bug or want to share device results?** Open a structured **Bug Report** in Issues or share compatibility feedback for other Snapdragon / Adreno handhelds in each repo's **Discussions** tab.

---

## Support

Every port here stays free and open source. If one of them saved you some tinkering or brought a favorite game back to your handheld, you can toss a tip toward my AI dev usage and extra Mali/Snapdragon test hardware on [GitHub Sponsors](https://github.com/sponsors/dmillerzx), [Ko-fi](https://ko-fi.com/dmillerzx), or [Buy Me a Coffee](https://buymeacoffee.com/dmillerzx). Zero pressure—just playing them and filing bug reports with logs helps plenty.
