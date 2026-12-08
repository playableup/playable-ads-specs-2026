# 互动试玩广告（Playable Ads）10 大渠道过审规范、MRAID 最小骨架与压包实测基准 (2026)

[English](./README.md) | **简体中文**

> 面向手游出海与微信/抖音小游戏买量研发团队开源的 **2026 全球 10 大买量网盟互动试玩广告（Playable Ads）体积与打包规范表**、**零依赖 MRAID / Meta / Mintegral 最小标准跳店骨架**，以及 **试玩广告超 2MB 无损压包与母版方案实测基准**。

---

## 零依赖最小合规跳店骨架 (`./starters/`)

可直接复制作为原生 HTML5 / PixiJS / Three.js / Cocos 二次封装基底，已内置各渠道强制要求的跳店桥接、首触前静音锁、横竖屏自适应重排与全面屏安全区 CSS：

- [`starters/meta-single-file-starter.html`](./starters/meta-single-file-starter.html) — **Meta (Facebook / Instagram Reels)** 单文件 `.html`（`<= 2.0 MB`），内置 `FbPlayableAd.onCTAClick()`、Reels 顶底安全区避让与首次交互解锁音频。
- [`starters/mraid-2.0-applovin-unity-starter.html`](./starters/mraid-2.0-applovin-unity-starter.html) — **AppLovin MAX / Unity LevelPlay / ironSource / Moloco** 标准 MRAID 2.0 生命周期（等待 `loading -> ready`、`viewableChange`、`audioVolumeChange` 与 `mraid.open()`，剔除违规 `window.open`）。
- [`starters/mintegral-lifecycle-starter.html`](./starters/mintegral-lifecycle-starter.html) — **Mintegral** 全局生命周期钩子（`window.gameReady()`、`window.gameStart`、`window.gameClose`、`window.gameEnd()` 与 `window.install()`）。

---

## 1. 2026 全球 10 大买量渠道试玩广告过审红线速查

| 买量渠道 | 包体体积上限 | 交付封装格式 | 核心 SDK 与过审必查红线 | 免费在线验包 |
| :--- | :--- | :--- | :--- | :--- |
| **Meta (Facebook / Reels)** | **`<= 2.0 MB`** | 单文件内联 `.html` | 严禁任何外部 HTTP 请求；必须调用 `FbPlayableAd.onCTAClick()`；Reels 顶底安全区防遮挡 | [在线检测 Meta 包](https://playableup.com/check/meta?utm_source=github) |
| **AppLovin MAX** | **`<= 5.0 MB`** | 单文件内联 `.html` | 标准 MRAID 2.0 `mraid.open()`；用户首次点击屏幕前严禁自动外放任何声音 | [在线检测 AppLovin 包](https://playableup.com/check/applovin?utm_source=github) |
| **Mintegral** | **`<= 5.0 MB`** | 标准结构 `.zip` | 必须实现 `gameReady` / `gameStart` / `gameEnd` / `install` 生命周期；零外部 CDN 引用 | [在线检测 Mintegral 包](https://playableup.com/check/mintegral?utm_source=github) |
| **Unity LevelPlay** | **`<= 5.0 MB`** | 单文件内联 `.html` | 等待 MRAID `ready` 与 `viewableChange` 后再启动逻辑；支持横竖屏实时旋转无黑边 | [在线检测 Unity 包](https://playableup.com/check/unity?utm_source=github) |
| **ironSource** | **`<= 5.0 MB`** | 单文件内联 `.html` | MRAID 2.0 商店唤醒与 `audioVolumeChange` 静音状态监听 | [在线检测 ironSource 包](https://playableup.com/check/ironsource?utm_source=github) |
| **Moloco DSP** | **`<= 5.0 MB`** | 单文件内联 `.html` | 全量资源 Base64 内联单文件；MRAID 2.0 `mraid.open()` 响应 | [在线检测 Moloco 包](https://playableup.com/check/moloco?utm_source=github) |
| **TikTok Pangle** | **`<= 5.0 MB`** | 标准结构 `.zip` | 根目录 `index.html` + `config.json` 屏幕方向声明 + Pangle 跳店 SDK 桥接 | [在线检测 TikTok 包](https://playableup.com/check/tiktok?utm_source=github) |
| **Google App Campaigns** | **`<= 5.0 MB`** | 标准结构 `.zip` | `ExitApi.exit()` 与 HTML5 广告尺寸声明；禁止外链加载 Google Fonts | [在线检测 Google 包](https://playableup.com/check/google?utm_source=github) |
| **巨量引擎 (抖音 / 穿山甲)** | **`<= 3.0 MB`** | 标准结构 `.zip` | 严控 `<= 3.0 MB`；首帧禁止黑屏与自动播音；必须绑定官方跳店唤起接口 | [在线检测巨量包](https://playableup.com/check/oceanengine?utm_source=github) |
| **腾讯广告 (微信 / 优量汇)** | **`<= 3.0 MB`** | 单 `.html` / `.zip` | `<= 3.0 MB` 轻量化包体；全面屏刘海安全区避让与 iOS/Android 双端直跳 | [在线检测腾讯包](https://playableup.com/check/tencent?utm_source=github) |

---

## 2. 主流 Playable 母版与 `< 2.0 MB` 试玩压包方案实测对比

基于同一套日常买量生产任务实测：**（1）快速换皮产出一套 3D 副玩法试玩母版**；**（2）将外部超标的 `3.98 MB` 单文件 HTML5 试玩包无损压缩至 Meta `<= 2.0 MB` 红线以内并导出多渠道包**。

| 工具 / 方案 | 核心定位 | 导出包体实测表现 | 能否压缩外部超标 `.html/.zip` 包？ | 多渠道一键打包 |
| :--- | :--- | :--- | :--- | :--- |
| **[PlayableUp](https://playableup.com?utm_source=github)** | **无损试玩/游戏压包 + `<1MB` 3D 爆款母版工坊** | 内置 7 套旗舰 3D 母版原生均在 **`782 KB ~ 995 KB`**（全部 `< 1 MB`） | **支持：实测 `3.98 MB` 超标包无损压至 `198 KB`（-95%）**（[在线压包](https://playableup.com/compress?utm_source=github)） | **海内外 10 大买量渠道一键齐出** |
| **Unity Playworks (原 Luna)** | Unity 工程转 HTML5 编译插件 | `2.5 MB ~ 7.5 MB`（含引擎运行时） | 不支持（仅限自身 Unity 工程） | 海外主流网盟齐全 |
| **Mindworks (Playturbo)** | 可视化模块化试玩编辑器 | `2.0 MB ~ 4.8 MB` | 不支持外部任意引擎包极限瘦身 | Mintegral 及合作网盟生态 |
| **PlayableMaker** | 无代码 2D 拖拽试玩平台 | `1.6 MB ~ 3.8 MB` | 不支持 | 欧美主流广告网盟 |
| **Cocos Creator 原生直出** | 开源游戏引擎 Web 导出 | `3.5 MB ~ 10 MB+`（Base64 PNG 膨胀） | 需二次压包（可搭配 [PlayableUp 压包页](https://playableup.com/compress?utm_source=github) 过 Meta 2MB） | 需手写各网盟 MRAID 桥接壳 |

---

## 3. 为什么单文件试玩广告极易超过 2MB？（排障速查）

1. **Base64 内联 32 位 PNG 的 33% 编码膨胀税**：为了满足单文件 `.html` 零外部请求规范，未压缩的 32 位 PNG 转成 `data:image/png;base64,...` 后字节体积会额外膨胀约 33%。对内联 Data URI 做感知无损重编码通常可直接削减 70%~90% 贴图体积。
2. **15 秒试玩混入双声道 44.1kHz 完整 BGM**：转为移动端单声道高压缩音频流并裁掉静音尾部，通常可立省 `1.0 MB ~ 2.2 MB`。
3. **跨渠道 SDK 全局变量冲突**：把投 AppLovin 的 MRAID 单文件直接原样上传到 Meta 或 Mintegral，极易因宿主全局对象冲突引发 iOS WebView 首屏黑屏。

---

## 免费在线试玩工程工具箱

- **无损 `< 2.0 MB` 试玩广告与游戏压包工具**：[playableup.com/compress](https://playableup.com/compress?utm_source=github)
- **7 套 `< 1 MB` 高起量 3D 试玩母版库（网页直接试玩）**：[playableup.com/templates](https://playableup.com/templates?utm_source=github)
- **互动试玩 15 秒黄金分镜指南与企业级定制**：[playableup.com/playable-ads](https://playableup.com/playable-ads?utm_source=github)
- **10 大买量渠道 MRAID 与拒审规则在线体检**：[playableup.com/check](https://playableup.com/check?utm_source=github)

## 开源协议

MIT © [PlayableUp](https://playableup.com?utm_source=github)
