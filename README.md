<div align="center">

# dougieshizzle (`@dmillerzx`)

**Native ARM64 Android ports, static recompilations, and zero-touch Retroid Pocket 5 tooling.**  
*Built on real hardware. Tested at 1080p 60 FPS.*

<p>
  <a href="https://github.com/dmillerzx/handheld-antigravity-toolkit"><img src="https://img.shields.io/badge/Android_11--16-ARM64_16KB_Ready-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 11-16 ARM64 16KB Ready"></a>
  <a href="https://github.com/dmillerzx/handheld-antigravity-toolkit"><img src="https://img.shields.io/badge/Verified-Retroid_Pocket_5_(SD865)-E02F44?style=for-the-badge" alt="Verified on Retroid Pocket 5"></a>
  <a href="https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest"><img src="https://img.shields.io/badge/Updates-Obtainium_%2B_Recompa-6A5ACD?style=for-the-badge" alt="Obtainium and Recompa"></a>
</p>
<p>
  <a href="https://github.com/sponsors/dmillerzx"><img src="https://img.shields.io/badge/Sponsor-dmillerzx-ea4aaa?style=flat-square&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
  <a href="https://ko-fi.com/dmillerzx"><img src="https://img.shields.io/badge/Ko--fi-dmillerzx-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://buymeacoffee.com/dmillerzx"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-dmillerzx-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black" alt="Buy Me a Coffee"></a>
</p>

</div>

I build and maintain native ARM64 Android ports (static recompilations and decompilations) alongside automated provisioning tools for the **Retroid Pocket 5** (Snapdragon 865 / Adreno 650). Everything targets `arm64-v8a` with full **16 KB page-size alignment** (`0x4000`, `zipalign -P 16`), so APKs run cleanly on Android 11 through Android 16 handhelds and phones alike—Odin 2, RP4 Pro, AyaNeo Pocket, Pixel Tensor, and beyond.

### How Every Release Gets Built

| Real Hardware, Not Just CI | Clean & 16 KB Ready | Zero-Friction Updates |
| :--- | :--- | :--- |
| Every APK runs live 30-second (and 5-minute soak) 1080p 60 FPS frame-pacing, thermal, memory, and audio xrun checks on a physical RP5. | Strictly source-only builds with zero bundled game assets, `apksigner` v3 verification, `.sha256` sidecars, and `0x4000` ELF alignment for Android 15/16. | One-tap updates through [Obtainium](https://github.com/ImranR98/Obtainium) and Recompa (`recompa.json`), plus in-app Turnip driver loaders, HD packs, and per-pad profiles. |

---

## Native Android Ports

Bring your own legally dumped PC files, ROMs, or disc images. All builds include native gamepad support, 16:9 widescreen, and signed Obtainium-ready releases.

| Game | Origin | Renderer | What's Inside | Repo | Latest APK & Downloads |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OutRun 2006: Coast 2 Coast** | PC / Arcade | SDL2 + Vulkan | 1080p 60 FPS, in-app HD packs, Edit Controls & per-pad profiles, moveable touch overlay, custom haptics | [dmillerzx/outrun2-decomp](https://github.com/dmillerzx/outrun2-decomp) | [![Release](https://img.shields.io/github/v/release/dmillerzx/outrun2-decomp?label=APK&style=flat-square)](https://github.com/dmillerzx/outrun2-decomp/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/outrun2-decomp/total?label=dl&color=blue&style=flat-square)](https://github.com/dmillerzx/outrun2-decomp/releases) |
| **Castlevania: SotN Ultimate** | PlayStation 1 | OpenGL ES 3.0 | 16:9 widescreen, dual-screen companion map, 2x XP/Drop QoL, GLES alpha fixes, 5 save-state slots | [dmillerzx/SymphonyRecomp-Ultimate-Android](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android) | [![Release](https://img.shields.io/github/v/release/dmillerzx/SymphonyRecomp-Ultimate-Android?label=APK&style=flat-square)](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/SymphonyRecomp-Ultimate-Android/total?label=dl&color=blue&style=flat-square)](https://github.com/dmillerzx/SymphonyRecomp-Ultimate-Android/releases) |
| **Diddy Kong Racing Recompiled** | Nintendo 64 | RT64 Vulkan | 1080p 60 FPS, Track Lab, rollback netplay, Adreno compute guards, crash-exit telemetry | [dmillerzx/DKR-R](https://github.com/dmillerzx/DKR-R) | [![Release](https://img.shields.io/github/v/release/dmillerzx/DKR-R?label=APK&style=flat-square)](https://github.com/dmillerzx/DKR-R/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/DKR-R/total?label=dl&color=blue&style=flat-square)](https://github.com/dmillerzx/DKR-R/releases) |
| **Banjo-Kazooie Recompiled** | Nintendo 64 | RT64 Vulkan + AdrenoTools | 16:9 widescreen, built-in Mesa Turnip loader, dual-trigger crouch, automatic ROM hydration | [dmillerzx/BanjoRecomp-Android](https://github.com/dmillerzx/BanjoRecomp-Android) | [![Release](https://img.shields.io/github/v/release/dmillerzx/BanjoRecomp-Android?label=APK&style=flat-square)](https://github.com/dmillerzx/BanjoRecomp-Android/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/BanjoRecomp-Android/total?label=dl&color=blue&style=flat-square)](https://github.com/dmillerzx/BanjoRecomp-Android/releases) |
| **SSX 3** | Original Xbox | Vulkan / GLES | 1080p 60 FPS, Vulkan `AHardwareBuffer` zero-copy, SPIR-V JIT + PSO cache, touch & gamepad | [dmillerzx/SSX3RecompAndroid](https://github.com/dmillerzx/SSX3RecompAndroid) | [![Release](https://img.shields.io/github/v/release/dmillerzx/SSX3RecompAndroid?label=APK&style=flat-square)](https://github.com/dmillerzx/SSX3RecompAndroid/releases/latest) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/SSX3RecompAndroid/total?label=dl&color=blue&style=flat-square)](https://github.com/dmillerzx/SSX3RecompAndroid/releases) |
| **TimeSplitters Collection (TS2 & FP)** *(Alpha)* | Original Xbox | Vulkan (`xboxrecomp`) | 1080p 60 FPS on RP5, in-app Turnip loader, native FFmpeg XMV movies, System Link / XLink UDP, opt-in gyro aim, AF `0-16x` | [dmillerzx/timesplitters-collection](https://github.com/dmillerzx/timesplitters-collection) | [![Release](https://img.shields.io/github/v/release/dmillerzx/timesplitters-collection?include_prereleases&label=Alpha&color=orange&style=flat-square)](https://github.com/dmillerzx/timesplitters-collection/releases) [![Downloads](https://img.shields.io/github/downloads/dmillerzx/timesplitters-collection/total?label=dl&color=blue&style=flat-square)](https://github.com/dmillerzx/timesplitters-collection/releases) |
| **DriftDroid (MKWii & Deluxe X.5)** *(Active Dev)* | Nintendo Wii | Dawn Vulkan (`Wiicompiled`) | Native PowerPC-to-ARM64 static recomp with Pulsar/Kamek `Code.pul` pipeline, AdrenoTools Turnip, and L2/R2 triggers | [dmillerzx/driftdroid](https://github.com/dmillerzx/driftdroid) | [![Source](https://img.shields.io/badge/Source-Active_Dev-orange?style=flat-square)](https://github.com/dmillerzx/driftdroid) |

---

## Hardware & GPU Compatibility

| Hardware Class | Status | Notes |
| :--- | :--- | :--- |
| **Snapdragon 865 / Adreno 650** *(Retroid Pocket 5)* | **Primary Target** | Verified 1080p 60 FPS with Mesa Turnip / AdrenoTools and stock Vulkan drivers. |
| **Snapdragon 8 Gen 1/2/3, Dimensity, Odin 2, RP4 Pro** | **Supported** | Standard `arm64-v8a` APKs with Android 11–16 (16 KB page) compatibility. |
| **ARM Mali & PowerVR** *(Exynos, Pixel Tensor, etc.)* | **Community-Tested** | Ships dedicated Mali (`0x13B5`) single-threaded PSO guards, Adreno compute guards, and crash-log capture. |

---

## 3-Step Handheld Quick Start

1. **Install [Obtainium](https://github.com/ImranR98/Obtainium/releases/latest)** (`app-arm64-v8a-release.apk`) on your handheld (or use Recompa for supported native ports).
2. **Import [`obtainium-emulation-pack-latest.json`](https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest)** to track all 34 emulators, frontends, and native Android ports automatically.
3. **Provision configs, saves, and ROM layout** with [handheld-antigravity-toolkit](https://github.com/dmillerzx/handheld-antigravity-toolkit) and your own legally dumped game files.

---

## Tooling & Recompilers

| Project | What It Does |
| :--- | :--- |
| **[handheld-antigravity-toolkit](https://github.com/dmillerzx/handheld-antigravity-toolkit)** | Zero-touch ADB provisioning, config snapshots, save backups, 30s/300s RP5 benchmark gates, and a [master Obtainium manifest](https://github.com/dmillerzx/handheld-antigravity-toolkit/blob/main/configs/rp5_master_obtainium.json). |
| **[Obtainium-Emulation-Pack](https://github.com/dmillerzx/Obtainium-Emulation-Pack)** | Curated 34-app Obtainium import pack covering emulators, frontends, and native Android ports. |
| **[RecompOne](https://github.com/dmillerzx/RecompOne)** | PS1 static recompiler and GLES/Vulkan runtime behind Symphony of the Night Ultimate. |
| **[xboxrecomp](https://github.com/dmillerzx/xboxrecomp)** | Original Xbox static recompiler turning Xbox XBE binaries into native ARM64/PC executables. |
| **[Wiicompiled](https://github.com/dmillerzx/Wiicompiled)** | Wii static recompiler translating Mario Kart Wii and Deluxe X.5 (Pulsar/Kamek) PowerPC code into native C++/ARM64. |

---

## Credits

None of these ports happen in a vacuum. They stand on the work of upstream decomp, recomp, and driver authors:

[ThatGuyMcd](https://github.com/ThatGuyMcd) · [AurelioB](https://github.com/AurelioB) · [sergiomanzur/SymphonyRecomp](https://github.com/sergiomanzur/SymphonyRecomp) · [renanbianchi/sotn-ultimate](https://github.com/renanbianchi/sotn-ultimate) · [DouglasHalse/SSX3RecompAndroid](https://github.com/DouglasHalse/SSX3RecompAndroid) · [N64Recomp](https://github.com/N64Recomp/N64Recomp) · [RT64](https://github.com/rt64/rt64) · [RecompOne](https://github.com/dmillerzx/RecompOne) · [phobos665](https://github.com/phobos665) · [sorin-c](https://github.com/sorin-c) · [patchzyy/Wiicompiled](https://github.com/patchzyy/Wiicompiled) · [dorPXP/driftdroid](https://github.com/dorPXP/driftdroid) · [bylaws/libadrenotools](https://github.com/bylaws/libadrenotools)

---

## Quick FAQ

- **Where do I get game data?** Every repo and APK here is strictly source-only. Bring your own legally dumped PC installs, ROMs, or disc images.
- **How do I stay up to date?** Import [obtainium-emulation-pack-latest.json](https://github.com/dmillerzx/Obtainium-Emulation-Pack/releases/latest) into Obtainium (or subscribe in Recompa) for automatic update alerts straight from GitHub Releases.
- **Hit a crash or want to report another device?** Open a structured **Bug Report** in that repo's Issues tab with your device model, Android version, and logcat/crash output. Feedback from other Snapdragon, Dimensity, Mali, and Pixel Tensor handhelds helps a ton.

---

## Support

Everything here stays free and open source. If one of these ports brought a favorite game back to your handheld—or saved you a weekend of tweaking—you can chip in toward AI dev compute and extra Mali/Snapdragon test hardware on [GitHub Sponsors](https://github.com/sponsors/dmillerzx), [Ko-fi](https://ko-fi.com/dmillerzx), or [Buy Me a Coffee](https://buymeacoffee.com/dmillerzx). Zero pressure. Just playing them and filing good bug reports helps plenty.
