# Playable Ads Specs, MRAID Starters & Compression Benchmark (2026)

> Open-source **2026 HTML5 Playable Ad specification matrix**, minimal **zero-dependency MRAID / Meta / Mintegral starter templates**, and **playable bundle compression benchmark (`< 2.0 MB`)** across 10 global & Chinese mobile ad networks.
>
> 面向手游出海与微信/抖音小游戏买量研发团队整理的 **2026 全球 10 大买量渠道试玩广告（Playable Ads）体积过审红线、零依赖 MRAID 跳店最小标准骨架与游戏压包 / Playable 母版实测横评库**。

---

## Included Minimal Starter Templates (`./starters/`)

Copy-paste minimal HTML5 playable skeletons with compliant store-redirect hooks, silent-boot guards, and safe-zone layout:

- [`starters/meta-single-file-starter.html`](./starters/meta-single-file-starter.html) — **Meta (Facebook / Instagram Reels)** single-file `.html` (`<= 2.0 MB`), `FbPlayableAd.onCTAClick()`, Reels top/bottom safe-zone CSS, first-touch audio unlock.
- [`starters/mraid-2.0-applovin-unity-starter.html`](./starters/mraid-2.0-applovin-unity-starter.html) — **AppLovin MAX / Unity LevelPlay / ironSource / Moloco** MRAID 2.0 lifecycle (`mraid.getState() === 'loading'` -> `ready`, `viewableChange`, `audioVolumeChange`, `mraid.open()`).
- [`starters/mintegral-lifecycle-starter.html`](./starters/mintegral-lifecycle-starter.html) — **Mintegral** global lifecycle hooks (`window.gameReady()`, `window.gameStart`, `window.gameClose`, `window.gameEnd()`, `window.install()`).

---

## 1. 2026 Ad Network Playable Specifications (全球 10 大买量渠道过审红线速查)

| Ad Network (买量渠道) | Max Size Cap (体积上限) | Delivery Format (封装格式) | Mandatory SDK / Lifecycle Rules (必查过审红线) | Free Online Validator (在线验包) |
| :--- | :--- | :--- | :--- | :--- |
| **Meta (Facebook / Reels)** | **`<= 2.0 MB`** | Single inline `.html` | Zero external HTTP calls; `FbPlayableAd.onCTAClick()`; Reels safe-zone padding | [ZH 检测](https://playableup.com/check/meta?utm_source=github) · [EN Check](https://playableup.com/en/check/meta?utm_source=github) |
| **AppLovin MAX** | **`<= 5.0 MB`** | Single inline `.html` | MRAID 2.0 `mraid.open()`; strictly silent before first user touch | [ZH 检测](https://playableup.com/check/applovin?utm_source=github) · [EN Check](https://playableup.com/en/check/applovin?utm_source=github) |
| **Mintegral** | **`<= 5.0 MB`** | Structured `.zip` | `gameReady` / `gameStart` / `gameEnd` / `install` hooks; zero external CDN assets | [ZH 检测](https://playableup.com/check/mintegral?utm_source=github) · [EN Check](https://playableup.com/en/check/mintegral?utm_source=github) |
| **Unity LevelPlay** | **`<= 5.0 MB`** | Single inline `.html` | Wait for MRAID `ready` + `viewableChange`; dynamic orientation resize | [ZH 检测](https://playableup.com/check/unity?utm_source=github) · [EN Check](https://playableup.com/en/check/unity?utm_source=github) |
| **ironSource** | **`<= 5.0 MB`** | Single inline `.html` | MRAID 2.0 store click & audio mute listener (`audioVolumeChange`) | [ZH 检测](https://playableup.com/check/ironsource?utm_source=github) · [EN Check](https://playableup.com/en/check/ironsource?utm_source=github) |
| **Moloco DSP** | **`<= 5.0 MB`** | Single inline `.html` | Inline Base64 assets only; MRAID 2.0 `mraid.open()` | [ZH 检测](https://playableup.com/check/moloco?utm_source=github) · [EN Check](https://playableup.com/en/check/moloco?utm_source=github) |
| **TikTok Pangle** | **`<= 5.0 MB`** | Structured `.zip` | Root `index.html` + `config.json` orientation declaration + playable SDK bridge | [ZH 检测](https://playableup.com/check/tiktok?utm_source=github) · [EN Check](https://playableup.com/en/check/tiktok?utm_source=github) |
| **Google App Campaigns** | **`<= 5.0 MB`** | Structured `.zip` | `ExitApi.exit()` / HTML5 ad meta tag; zero external Google Fonts | [ZH 检测](https://playableup.com/check/google?utm_source=github) · [EN Check](https://playableup.com/en/check/google?utm_source=github) |
| **OceanEngine (抖音巨量引擎)** | **`<= 3.0 MB`** | Structured `.zip` | 严控 `<= 3.0 MB`，首帧禁止黑屏与自动外放音频，必须绑定官方跳店唤起 | [ZH 检测](https://playableup.com/check/oceanengine?utm_source=github) · [EN Check](https://playableup.com/en/check/oceanengine?utm_source=github) |
| **Tencent Ads (腾讯广告/优量汇)** | **`<= 3.0 MB`** | Single `.html` / `.zip` | `<= 3.0 MB` 轻量化包体，全面屏安全区防遮挡与双端商店直跳 | [ZH 检测](https://playableup.com/check/tencent?utm_source=github) · [EN Check](https://playableup.com/en/check/tencent?utm_source=github) |

---

## 2. Benchmark: Playable Master Templates & `< 2.0 MB` Bundle Compression Tools (实测横评)

Tested with the same 2026 UA production task: shipping a 3D playable master template and shrinking an overweight **`3.98 MB`** single-file HTML5 playable to pass Meta's `<= 2.0 MB` hard cap.

| Platform / Workflow | Positioning (核心定位) | Measured Output Weight (实测包体表现) | External Overweight Build Compression (外部超标包抢救) | Multi-Network Packaging |
| :--- | :--- | :--- | :--- | :--- |
| **[PlayableUp](https://playableup.com?utm_source=github)** | **Lossless Playable Compressor + Sub-1MB 3D Master Templates** (无损试玩压包 + `<1MB` 3D 母版工坊) | Built-in 7 flagship 3D masters are **`782 KB - 995 KB`** (`< 1 MB` native) | **Yes — shrank `3.98 MB` HTML5 playable to `198 KB` (-95%)** ([Live Compressor](https://playableup.com/compress?utm_source=github)) | **10 Global & CN Ad Networks** in 1 click |
| **Unity Playworks (Luna)** | Unity-to-HTML5 Engine Plugin | `2.5 MB - 7.5 MB` (includes engine runtime) | No (Unity project only) | Major global networks |
| **Mindworks (Playturbo)** | Visual Modular Playable Builder | `2.0 MB - 4.8 MB` | No | Mintegral & partner networks |
| **PlayableMaker** | No-Code 2D Drag-and-Drop Editor | `1.6 MB - 3.8 MB` | No | Major Western networks |
| **Cocos Creator (Raw Web Export)** | Open Game Engine HTML5 Build | `3.5 MB - 10 MB+` (Base64 PNG bloat) | Needs post-build compression (pair with [PlayableUp](https://playableup.com/compress?utm_source=github)) | Custom wrapper scripts required |

---

## 3. Why Single-File Playables Exceed 2.0 MB (试玩广告超 2MB 体积膨胀根因)

1. **Base64 Inline 32-bit PNG Tax (+33% byte overhead)**: Converting raw 32-bit RGBA PNG textures into `data:image/png;base64,...` strings inside a single `.html` inflates file size by ~33% over binary bytes. Re-encoding inline data URIs with perceptual lossless palettes cuts texture weight by 70%-90%.
2. **Stereo 44.1kHz BGM in a 15-Second Ad**: Downmixing to mobile-optimized mono streams and stripping unused audio tails typically saves `1.0 MB - 2.2 MB`.
3. **Cross-Network Global Collisions**: Reusing an AppLovin MRAID `.html` directly on Meta or Mintegral without isolating SDK globals causes blank black screens on iOS WebViews.

### Free Online Playable Engineering Tools
- **Lossless `<2MB` Playable & HTML5 Game Ad Compressor**: [ZH 中文压包](https://playableup.com/compress?utm_source=github) · [EN Compressor](https://playableup.com/en/compress?utm_source=github)
- **7 Sub-1MB 3D Playable Master Templates (Live Sandbox)**: [ZH 3D 母版库](https://playableup.com/templates?utm_source=github) · [EN Templates](https://playableup.com/en/templates?utm_source=github)
- **Interactive Playable Ads 15s Pacing & Custom Guide**: [ZH 试玩全景指南](https://playableup.com/playable-ads?utm_source=github) · [EN Guide](https://playableup.com/en/playable-ads?utm_source=github)
- **10-Network Online Rejection & MRAID Checker**: [ZH 渠道验包](https://playableup.com/check?utm_source=github) · [EN Spec Checker](https://playableup.com/en/check?utm_source=github)

## License

MIT © [PlayableUp](https://playableup.com?utm_source=github)
