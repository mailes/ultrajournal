<p align="center">
  <img src="assets/hero_banner.png" alt="超级日记 UltraJournal — 100% 离线端侧 AI 日记" width="100%" />
</p>

<h1 align="center">超级日记 · UltraJournal</h1>

<p align="center">
  <strong>一款安静、私密、100% 离线运行的 iOS、macOS &amp; Android 端侧 AI 日记 — 本地语音转写 + 本地大模型，数据永不离开你的设备。</strong>
</p>

<p align="center">
  <a href="https://ultrajournal.app/index.html"><img src="https://img.shields.io/badge/官方网站-ultrajournal.app-1a1a1a?style=flat-square&logo=safari&logoColor=white" alt="中文官网" /></a>
  <a href="https://ultrajournal.app/index_en.html"><img src="https://img.shields.io/badge/English_Site-ultrajournal.app-4a4a4a?style=flat-square" alt="English Website" /></a>
  <a href="https://apps.apple.com/cn/app/id6743664478"><img src="https://img.shields.io/badge/iOS_%26_macOS-Universal_Purchase-007AFF?style=flat-square&logo=apple&logoColor=white" alt="iOS & macOS 通用购买" /></a>
  <img src="https://img.shields.io/badge/macOS-v2.8.0_已上线-111111?style=flat-square&logo=apple&logoColor=white" alt="macOS v2.8.0 已上线" />
  <img src="https://img.shields.io/badge/AI-100%25_端侧离线-2E7D32?style=flat-square" alt="100% 端侧离线" />
  <a href="https://x.com/workskilltools"><img src="https://img.shields.io/badge/X-@workskilltools-000000?style=flat-square&logo=x&logoColor=white" alt="X @workskilltools" /></a>
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong> · <a href="./CHANGELOG.md">更新日志</a> · <a href="./PRIVACY.md">隐私架构说明</a> · <a href="https://github.com/mailes/ultrajournal/issues">反馈与建议</a>
</p>

---

> **关于本仓库**：超级日记（UltraJournal）是一款闭源独立商业应用。本公开仓库用于**产品功能展示、版本更新日志、端侧隐私架构透明说明，以及用户社区反馈（Issue Tracker）**。欢迎在这里提交 Bug 反馈、功能建议，或交流 iOS 端侧 AI 工程实践。

---

## v2.6.0 实机演示

<p align="center">
  <img src="assets/demo_zh.gif" alt="超级日记 2.6.0 中文实机演示" width="320" />
</p>

### 界面预览

<table>
  <tr>
    <td align="center" width="25%">
      <img src="assets/screen_en_timeline_capsule.png" alt="时间线与时间胶囊" width="210" /><br />
      <sub><strong>时间线与时间胶囊</strong><br />手工火漆封印，写给未来的自己</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screen_en_voice_stage.png" alt="全屏沉浸语音舞台" width="210" /><br />
      <sub><strong>全屏沉浸语音舞台</strong><br />呼吸水墨光晕与高光时刻标记</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screen_en_calendar_lamp.png" alt="灵动岛下拉黄铜拉绳灯" width="210" /><br />
      <sub><strong>灵动岛下拉彩蛋交互</strong><br />120fps 纯 SwiftUI Canvas 动画</sub>
    </td>
    <td align="center" width="25%">
      <img src="assets/screen_en_memories_polaroid.png" alt="回忆与本地问答" width="210" /><br />
      <sub><strong>回忆与「问问你的日记」</strong><br />拍立得吐片与 100% 离线 RAG</sub>
    </td>
  </tr>
</table>

---

## 为什么做「超级日记」？

绝大多数 AI 日记应用都会把你最私密的心事上传到云端大模型 API。**超级日记坚持把一切留在你的设备本地——包括 AI 本身。**

- **零云端 AI 上传**：语音转文字、口语润色、标题与情绪提炼、超级记忆提取、离线日记问答，全部基于 Apple Silicon 本地算力完成，开启飞行模式依然可用。
- **不强制注册，拒绝订阅焦虑**：核心记录、本地语音转写与端侧 AI 无需登录账号即可使用，支持一次买断的终身 Pro 权益。
- **有温度的纸感与微交互**：纸质主题配色、有机形态火漆封印，以及从灵动岛生长出来的 120fps 纯 SwiftUI `Canvas` 物理动效。

---

## v2.8.0 核心亮点（macOS 原生版已上线 · Universal Purchase 三端通用）

- **macOS 2.8.0 原生版上架 Mac App Store**（[前往 App Store 下载](https://apps.apple.com/cn/app/id6743664478)）：三栏原生 SwiftUI + AppKit 书卷写作工作台、专注模式（`⌘⇧F`）、菜单栏速记、Touch ID 私密日记本锁、年度热力图桌面小组件、SenseVoice 离线语音转写、Mac 大内存本地 Qwen3.5 BYOM（4B/8B/14B `.gguf`）与精致暖米纸 A4 PDF 导出。
- **Universal Purchase 三端通用买断**：一次买断同时拥有 iPhone、iPad 与 Mac 原生版（已购 iOS 永久版自动解锁 Mac），支持 iCloud 私有云（`CKSyncEngine`）、局域网 6 位码零云端互传与 Apple Handoff 跨设备接力。

## v2.7.0 核心亮点

- **零摩擦捕获体系（iOS）**：新增**灵动岛 Live Activity 实时语音记录**（紧凑态呼吸点+计时器、展开态 16 柱实时波形与可交互「暂停/完成」按钮）、控制中心 / 锁屏 / Action Button 一键直达语音舞台与今日碎片追加、Siri「每日仪式」快捷指令自动化，以及**「选图成篇」照片日记**（一次选 1–9 张照片自动读取 EXIF 拍摄时间、GPS 地点与天气摘要一键成篇）。
- **端侧 AI 2.0（iOS & Android）**：
  - **100% 离线 AI《每周来信》**：回忆主页顶部暖纸信封卡片，端侧本地生成本周主旋律、回信正文、高光瞬间与下周轻提醒（严格屏蔽未拆封时间胶囊，支持规则降级、永久存档与 3x 暖纸长图导出）。
  - **BYOM 本地 `.gguf` 自由模型 & 实时推理仪表盘**：双端支持导入任意兼容 `llama.cpp` 的本地 `.gguf` 模型（iOS 内置 22% 物理内存 Jetsam 保护与 `n_ctx = 2048` 限幅），设置页实时展示 **tok/s 生成速度**、**TTFT 首字延迟**、**峰值内存（MB）** 与 **`0 B Uploaded`** 离线验证。
  - **离线「人物 & 主题」脉络**：端侧提取高频标签、地点与实体胶囊，点击即可按时间线回看相关日记切片。
- **桌面仪式感与隐私安全分享（iOS & Android）**：
  - **GitHub 风格「年度记录热力图」桌面小组件**：iOS `WidgetKit`（支持主题强调色 / 心情色温切换）与 Android `Glance` 同步落地，支持中号 16 周与大号全年 52 周，适配浅色、暖米纸与暗黑桌面。
  - **隐私安全「金句摘录分享卡」**：从日记中点选 1–3 句，自由切换暖米纸 / 简约白 / 午夜墨底纹，独立开关日期、地点与落款水印，不泄露私密正文即可优雅分享。
- **双端零云端直连与自由排版**：
  - **iOS ↔ Android 局域网扫码增量互传**：同一 Wi-Fi / 热点下一次性 6 位配对码 + 二维码直连，按 Entry UUID + 更新时间双向增量同步文字与图片语音，全程零公网服务器。
  - **回忆页自定义排版 & Android 列表视觉对齐**：双端支持自由排序或隐藏回忆页各模块，Android 时间线补齐日记本彩色胶囊与语音角标，内置写作模板全面适配中英双语。

## v2.6.0 核心亮点

- **全屏沉浸语音舞台**：打开即录的专注语音日记界面，配备随纸张主题自适应的呼吸水墨光晕、实时声波可视化、高光时间点标记（`★`）、超过 3 秒防误删确认、录屏防息屏、来电/中断自动暂停，以及舞台内一键本地 AI 润色。
- **灵动岛下拉彩蛋交互**：在日记列表、日历、回忆三个页面下拉，即可从灵动岛唤出 120fps 纯 SwiftUI `Canvas` 动画：
  - **经典墨韵**（免费默认）
  - **玩趣 3D**（小猫拍磁带 / 黄铜拉绳台灯 / 显影拍立得）、**星空航行**、**春日樱吹雪**（终身 Pro）。
- **时间胶囊**：写一封给未来的信，盖上手工有机火漆封印。内置 **6 处防剧透隔离机制**（时间线、日历、搜索、Spotlight、桌面小组件、回忆与本地 RAG 均自动屏蔽未到期内容），支持到期提醒与开封仪式。
- **Flomo 式当日碎片追加 & 每日仪式**：无心理负担地向今日日记追加带时间戳的灵感碎片（`── HH:mm ──`）；新增晨间 / 晚间三问引导卡片与 15 秒呼吸倒计时；编辑过程具备崩溃自动恢复草稿保护。
- **100% 离线「问问你的日记」**：基于端侧 `NLTagger` + BM25 检索 + 时间/情绪意图解析，用自然语言回顾过往记忆，返回可点击跳转的引用卡片；即便未下载大模型也能优雅降级运行。

完整版本演进请查看 [CHANGELOG.md](./CHANGELOG.md)。

---

## 端侧 AI 架构设计

在 iOS 严格的应用内存限制（约 1.5–2 GB Jetsam 红线）下同时跑语音识别和本地大语言模型，核心在于**互斥的生命周期调度**：

```mermaid
flowchart LR
    A["麦克风录音"] --> B["SenseVoice-Small INT8\n(sherpa-onnx 端侧转写)"]
    B -->|"1. 转写完成即刻卸载"| C["释放内存\n(互斥生命周期)"]
    C -->|"2. 按需加载"| D["Qwen3.5-0.8B GGUF\n(llama.cpp + Metal GPU)"]
    D -->|"GBNF JSON 语法约束"| E["口语润色 / 标题 /\n情绪 / 超级记忆"]
    F["自然语言提问"] --> G["NLTagger + BM25\n(本地 RAG 检索)"]
    G -->|"Top-K 片段"| D
    D --> H["带引用卡片的回答\n(全程 100% 离线)"]
```

- **离线语音识别**：`SenseVoice-Small INT8`（基于 `sherpa-onnx`），兼顾中英双语准确率与速度。
- **本地大语言模型**：量化版 `Qwen3.5-0.8B`（GGUF），通过 `llama.cpp` + **Metal GPU 加速**推理，并结合 **GBNF 语法约束**确保稳定的结构化 JSON 输出。
- **内存互斥策略**：语音转写完成后立即释放 SenseVoice 模型内存，再加载 Qwen 执行润色或记忆分析，有效避免 iOS 内存溢出闪退。
- **零上传承诺**：详见 [PRIVACY.md](./PRIVACY.md)。

---

## 平台与上线状态

| 平台 | 当前状态 | 链接 |
| :--- | :--- | :--- |
| **iOS（iPhone / iPad）** | App Store 已上线（支持 Universal Purchase 三端通用） | [App Store](https://apps.apple.com/cn/app/id6743664478) · [ultrajournal.app](https://ultrajournal.app/index.html) |
| **macOS 原生版** | **v2.8.0 已上线 Mac App Store**（Universal Purchase） | [Mac App Store](https://apps.apple.com/cn/app/id6743664478) |
| **Android** | **v2.9.0 官方直装 APK 已发布**（76 MB · 本地语义检索「问日记」、人物记忆档案、年度回忆故事卡、iPhone / Mac 局域网 6 位码互传） | [官网直链下载](https://api.ultrajournal.app/api/v1/downloads/android/UltraJournal-2.9.0-cn-release.apk) · [GitHub Releases](https://github.com/mailes/ultrajournal/releases/tag/v2.9.0-android) |
| **官方网站** | 已上线（支持简体中文 / English） | [中文官网](https://ultrajournal.app/index.html) · [English](https://ultrajournal.app/index_en.html) |

---

## 反馈与交流

如果你有任何使用建议、主题灵感、Bug 反馈，或者对 iOS 端侧 AI 技术感兴趣：

- **提交 Bug 反馈**：[新建 Bug Issue](https://github.com/mailes/ultrajournal/issues/new?template=bug_report.md)
- **提交功能建议**：[新建功能建议 Issue](https://github.com/mailes/ultrajournal/issues/new?template=feature_request.md)
- **关注开发者**：[@workskilltools on X](https://x.com/workskilltools) · 由 Mailes 独立开发（15 年+ 全栈与移动端开发经验，同时在打磨 [workskill.tools](https://workskill.tools)）

---

<p align="center">
  <sub>献给依然相信「内心独白只应属于自己」的记录者。</sub>
</p>
