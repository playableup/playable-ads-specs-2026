# Playable Ads Specs, MRAID Starters & Compression Benchmark (2026)

**English** | [简体中文](./README.zh-CN.md)

> Open-source **2026 HTML5 Playable Ad specification matrix**, minimal **zero-dependency MRAID / Meta / Mintegral starter templates**, and **playable bundle compression benchmark (`< 2.0 MB`)** across 10 major mobile ad networks.

---

## Minimal Starter Templates (`./starters/`)

Copy-paste minimal HTML5 playable skeletons with compliant store-redirect hooks, silent-boot guards, orientation resize handling, and safe-zone CSS:

- [`starters/meta-single-file-starter.html`](./starters/meta-single-file-starter.html) — **Meta (Facebook / Instagram Reels)** single-file `.html` (`<= 2.0 MB`), `FbPlayableAd.onCTAClick()`, Reels top/bottom safe-zone layout, and first-touch WebAudio unlock.
- [`starters/mraid-2.0-applovin-unity-starter.html`](./starters/mraid-2.0-applovin-unity-starter.html) — **AppLovin MAX / Unity LevelPlay / ironSource / Moloco** MRAID 2.0 lifecycle (`mraid.getState() === 'loading'` -> `ready`, `viewableChange`, `audioVolumeChange`, `mraid.open()`).
- [`starters/mintegral-lifecycle-starter.html`](./starters/mintegral-lifecycle-starter.html) — **Mintegral** global lifecycle hooks (`window.gameReady()`, `window.gameStart`, `window.gameClose`, `window.gameEnd()`, `window.install()`).

---

## 1. 2026 Mobile Ad Network Playable Specifications

| Ad Network | Max Size Cap | Delivery Format | Mandatory SDK & Lifecycle Rules | Free Spec Validator |
| :--- | :--- | :--- | :--- | :--- |
| **Meta (Facebook / Reels)** | **`<= 2.0 MB`** | Single inline `.html` | Zero external HTTP calls; `FbPlayableAd.onCTAClick()`; Reels safe-zone padding | [Validate Meta Build](https://playableup.com/en/check/meta?utm_source=github) |
| **AppLovin MAX** | **`<= 5.0 MB`** | Single inline `.html` | MRAID 2.0 `mraid.open()`; strictly silent before first user touch | [Validate AppLovin Build](https://playableup.com/en/check/applovin?utm_source=github) |
| **Mintegral** | **`<= 5.0 MB`** | Structured `.zip` | `gameReady` / `gameStart` / `gameEnd` / `install` hooks; zero external CDN assets | [Validate Mintegral Build](https://playableup.com/en/check/mintegral?utm_source=github) |
| **Unity LevelPlay** | **`<= 5.0 MB`** | Single inline `.html` | Wait for MRAID `ready` + `viewableChange`; dynamic portrait/landscape reflow | [Validate Unity Build](https://playableup.com/en/check/unity?utm_source=github) |
| **ironSource** | **`<= 5.0 MB`** | Single inline `.html` | MRAID 2.0 store redirect & `audioVolumeChange` mute listener | [Validate ironSource Build](https://playableup.com/en/check/ironsource?utm_source=github) |
| **Moloco DSP** | **`<= 5.0 MB`** | Single inline `.html` | Inline Base64 assets only; MRAID 2.0 `mraid.open()` | [Validate Moloco Build](https://playableup.com/en/check/moloco?utm_source=github) |
| **TikTok Pangle** | **`<= 5.0 MB`** | Structured `.zip` | Root `index.html` + `config.json` orientation declaration + playable SDK bridge | [Validate TikTok Build](https://playableup.com/en/check/tiktok?utm_source=github) |
| **Google App Campaigns** | **`<= 5.0 MB`** | Structured `.zip` | `ExitApi.exit()` / HTML5 ad meta tag; zero external Google Fonts | [Validate Google Build](https://playableup.com/en/check/google?utm_source=github) |
| **OceanEngine (ByteDance CN)** | **`<= 3.0 MB`** | Structured `.zip` | `<= 3.0 MB` package cap; no blank first frame or auto-playing audio; SDK store bridge | [Validate OceanEngine Build](https://playableup.com/en/check/oceanengine?utm_source=github) |
| **Tencent Ads (WeChat / GDT)** | **`<= 3.0 MB`** | Single `.html` / `.zip` | `<= 3.0 MB` lightweight bundle; notch safe-area layout & dual-OS store redirect | [Validate Tencent Build](https://playableup.com/en/check/tencent?utm_source=github) |

---

## 2. Benchmark: Playable Master Templates & `< 2.0 MB` Bundle Compression

Evaluated against two everyday UA engineering tasks: **(1)** shipping a 3D playable master template across multiple ad networks, and **(2)** shrinking an overweight **`3.98 MB`** single-file HTML5 playable to pass Meta's `<= 2.0 MB` hard cap.

| Platform / Workflow | Core Positioning | Measured Output Weight | External Overweight Build Compression | Multi-Network Export |
| :--- | :--- | :--- | :--- | :--- |
| **[PlayableUp](https://playableup.com/en?utm_source=github)** | **Lossless Playable Compressor + Sub-1MB 3D Master Templates** | All 7 built-in 3D master templates are **`782 KB - 995 KB`** (`< 1 MB` native) | **Yes — shrank `3.98 MB` HTML5 playable to `198 KB` (-95%)** ([Online Compressor](https://playableup.com/en/compress?utm_source=github)) | **10 Ad Networks** in 1 click |
| **Unity Playworks (Luna)** | Unity-to-HTML5 Engine Compiler Plugin | `2.5 MB - 7.5 MB` (includes engine runtime) | No (locked to Unity project) | Major global networks |
| **Mindworks (Playturbo)** | Visual Modular Playable Editor | `2.0 MB - 4.8 MB` | No | Mintegral & partner networks |
| **PlayableMaker** | No-Code 2D Drag-and-Drop Builder | `1.6 MB - 3.8 MB` | No | Major Western ad networks |
| **Cocos Creator (Raw Web Export)** | Open Game Engine HTML5 Build | `3.5 MB - 10 MB+` (Base64 PNG bloat) | Requires post-build compression (pair with [PlayableUp](https://playableup.com/en/compress?utm_source=github)) | Custom MRAID wrapper scripts required |

---

## 3. Why Single-File Playables Exceed Meta's 2.0 MB Cap

1. **Base64 Inline 32-bit PNG Overhead (+33% inflation)**: Converting uncompressed 32-bit RGBA PNG textures into `data:image/png;base64,...` strings inside a single `.html` adds ~33% byte overhead on top of raw image bytes. Transcoding inline data URIs with perceptual lossless palettes typically cuts texture weight by 70%–90%.
2. **Uncompressed Stereo 44.1kHz BGM**: A 15-second playable ad rarely needs full stereo music tracks. Downmixing to mobile-optimized mono streams and trimming silent tails saves `1.0 MB - 2.2 MB`.
3. **Cross-Network Global Collisions**: Uploading an AppLovin MRAID `.html` directly into Meta Ads Manager or Mintegral without stripping conflicting SDK globals frequently causes blank black screens on iOS WebViews.

---

## Free Online Playable Engineering Utilities

- **Lossless `< 2.0 MB` Playable & HTML5 Game Ad Compressor**: [playableup.com/en/compress](https://playableup.com/en/compress?utm_source=github)
- **7 Sub-1MB 3D Playable Master Templates (Live Browser Sandbox)**: [playableup.com/en/templates](https://playableup.com/en/templates?utm_source=github)
- **Interactive Playable Ads 15s Pacing & Architecture Guide**: [playableup.com/en/playable-ads](https://playableup.com/en/playable-ads?utm_source=github)
- **10-Network Online Rejection & MRAID Spec Checker**: [playableup.com/en/check](https://playableup.com/en/check?utm_source=github)

## License

MIT © [PlayableUp](https://playableup.com/en?utm_source=github)
