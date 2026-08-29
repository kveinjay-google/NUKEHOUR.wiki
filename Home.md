# NukeHour

**NukeHour** 是一个面向 **iOS 和 iPadOS** 的独立 RTS 项目，基于开源的 **OpenRA 引擎**开发。

项目重点是让 OpenRA 运行时更适合 Apple 移动设备，包括原生触控操作、移动端界面适配、性能优化，以及支持用户自行导入其合法拥有的兼容游戏数据。

> **NukeHour 不包含任何商业游戏资源。**

用户需要自行提供其合法获得并有权使用的兼容游戏数据。

---

## 项目简介

NukeHour 的目标，是在 iPhone 和 iPad 上提供经典即时战略游戏体验，同时明确区分以下内容：

* 开源游戏引擎
* NukeHour 平台适配代码
* NukeHour 原创内容
* 用户自行提供的商业游戏资源

项目的主要目标包括：

* 原生支持 iOS 和 iPadOS
* 针对触控操作优化 RTS 控制方式
* 适配 iPhone 和 iPad 的界面布局
* 针对 Apple Silicon 设备进行性能优化
* 支持本地导入游戏数据
* 支持离线运行
* 支持兼容的 OpenRA 内容
* 提供一套完全原创的内置演示内容，在无需商业游戏资源的情况下测试引擎

---

## 当前状态

NukeHour 目前仍处于积极开发阶段。

当前主要针对以下环境进行测试：

* iPhone
* iPad
* iPadOS
* Apple Silicon 开发环境

部分功能可能仍不完整、具有实验性质，或会在后续版本中发生变化。

目前的 NukeHour 应被视为：

**预发布软件（Pre-release Software）**

---

## 游戏数据

NukeHour **不会分发任何商业游戏文件**。

本项目仓库和应用程序计划仅包含：

* 开源引擎代码
* NukeHour 专用平台代码
* NukeHour 原创资源
* 配置和兼容层代码
* 依法允许重新分发的文件

以下类型的商业资源不会包含在 NukeHour 中：

* 原版游戏美术
* 原版音乐
* 原版视频
* 原版地图
* 原版音效
* 其他专有游戏数据

用户需要自行从其合法拥有并有权使用的来源获取并导入所需的兼容游戏数据。

---

## 原创演示内容

NukeHour 计划内置一套规模较小、完全原创的 RTS 演示内容。

该 Demo 无需用户导入任何商业游戏文件即可运行。

演示内容主要用于展示和测试：

* 单位选择
* 触控移动
* 战斗系统
* 寻路
* 单位生产
* 基础 AI
* 地图渲染
* 音频系统
* UI 交互
* 引擎整体性能

所有专门为 NukeHour Demo 制作的资源，均计划作为 NukeHour 的原创内容，并与任何第三方商业游戏资源保持独立。

---

## 与 OpenRA 的关系

NukeHour 基于 **OpenRA 项目**的修改版本进行开发。

OpenRA 是一个由 OpenRA 开发者和贡献者共同开发维护的开源即时战略游戏引擎。

NukeHour 是一个：

**独立开发项目**

并非 OpenRA 官方发行版本。

NukeHour：

* 不属于 OpenRA 官方项目
* 不由 OpenRA 项目维护
* 未暗示获得 OpenRA 项目的官方背书或赞助

OpenRA 官方项目：

https://github.com/OpenRA/OpenRA

---

## OpenRA 致谢

NukeHour 包含并修改了由 OpenRA 开发者和贡献者最初开发的软件代码。

OpenRA 原始代码的版权仍归其各自版权所有者所有。

本项目会保留适用的 OpenRA 原始贡献者信息和许可证声明。

相关内容包括：

* `AUTHORS`
* `COPYING`
* `THIRD_PARTY_LICENSES`
* OpenRA 原始代码提交历史

具体以仓库中实际文件为准。

感谢 OpenRA 社区长期以来对这一开源 RTS 引擎的开发和维护。

正是这些工作，使 NukeHour 项目的实现成为可能。

---

## 开源许可证

OpenRA 采用：

**GNU General Public License version 3 或更高版本（GPLv3+）**

进行授权。

NukeHour 中：

* 来源于 OpenRA 的代码
* 对 OpenRA 代码进行的修改
* 与 GPL 覆盖代码组合形成的相关程序代码

均按照适用的 GPL 条款进行分发。

对于已经公开分发的 NukeHour 构建版本，其对应源代码计划持续通过本项目仓库提供。

NukeHour 独立创作的以下内容可能采用不同的版权或许可证：

* 原创美术
* NukeHour 品牌素材
* 文档
* 原创 Demo 资源
* 其他独立创作内容

具体授权方式以对应文件中的声明为准。

在复制、修改或重新分发本项目之前，请先阅读仓库中的许可证文件。

---

## 商标与版权声明

NukeHour 是一个独立软件项目。

任何第三方：

* 商标
* 游戏名称
* Logo
* 角色
* 美术资源
* 音乐
* 音效
* 其他受版权保护的内容

均归其各自合法权利人所有。

NukeHour 不主张拥有任何第三方商业游戏内容的版权。

除非另有明确说明，否则：

**NukeHour 与任何原始游戏发行商、开发商、商标权利人或版权所有者不存在官方隶属、赞助、合作或背书关系。**

---

## Apple 平台

NukeHour 当前主要面向：

* iOS
* iPadOS

开发重点包括：

* 触控选择
* 点击移动
* 手势操作
* 移动端镜头控制
* 自适应 UI 缩放
* 高分辨率屏幕支持
* Apple Silicon 性能优化
* iPhone / iPad 输入方式适配

项目的目标并不是简单地把桌面版 RTS 界面搬到 iPad 上，而是让整个操作体验更符合触控设备的使用方式。

---

## 编译

随着 iOS 移植版本逐步稳定，本项目将提供更加完整的构建说明。

计划中的基本开发环境包括：

* macOS
* Xcode
* Apple 开发工具链
* OpenRA 所需依赖
* 兼容的 .NET 运行时和工具链
* NukeHour 源代码

根据具体版本和平台情况，可能还需要额外的平台配置。

---

## 参与贡献

NukeHour 目前仍处于快速开发阶段。

欢迎参与：

* Bug 报告
* 技术讨论
* 设备兼容性测试
* 性能分析
* 代码贡献
* 文档改进

如果计划提交较大的功能或架构修改，建议先创建 Issue 或 Discussion，与项目开发方向保持一致。

涉及 OpenRA 衍生代码的贡献，需要继续满足相应的 OpenRA / GPL 开源许可证要求。

---

## 开发原则

NukeHour 遵循几个核心原则。

### 引擎与商业资源必须分离

NukeHour 应能够在不打包任何第三方专有游戏内容的情况下运行、启动和进行基本测试。

---

### 移动端体验应当真正适合触控

目标不是：

“让一个桌面 RTS 勉强运行在 iPad 上。”

而是：

“让 RTS 在触控设备上拥有自然、清晰、高效的操作体验。”

---

### 兼容性不能建立在版权风险之上

任何商业游戏资源都应由用户自行提供。

用户应确保自己拥有合法获取、使用和导入这些资源的权利。

---

### 开源项目贡献必须得到清晰署名

NukeHour 会明确说明其与 OpenRA 的技术关系，并保留适用的原始许可证和贡献者信息。

---

## 免责声明

NukeHour 是实验性质的软件，目前不提供任何形式的质量或适用性保证。

用户需要自行确认其导入的：

* 游戏数据
* 商业资源
* 第三方内容

是否来自合法来源，并符合相关许可证、版权要求以及适用法律。

NukeHour 本身不会：

* 提供商业游戏资源
* 分发商业游戏资源
* 托管商业游戏资源
* 提供第三方专有资源下载服务

---

## 项目定位

**NukeHour**

面向 iOS 和 iPadOS 的独立 RTS 引擎适配项目。

基于 OpenRA。
为触控设备而设计。
不包含任何商业游戏资源。

# NukeHour

**NukeHour** is an independent RTS project for **iOS and iPadOS**, based on the open-source **OpenRA engine**.

The project focuses on adapting the OpenRA runtime for Apple devices with native touch controls, mobile-friendly UI, performance optimizations, and support for importing compatible game data owned by the user.

> **No commercial game assets are included with NukeHour.**

Users must provide their own legally obtained compatible game data.

---

## Overview

NukeHour aims to bring classic real-time strategy gameplay to iPhone and iPad while keeping the engine, platform integration, and bundled content clearly separated from commercial game assets.

Key goals include:

* Native iOS and iPadOS support
* Touch-optimized RTS controls
* iPhone and iPad interface adaptation
* Apple Silicon performance optimization
* Local game-data importing
* Offline gameplay
* Support for compatible OpenRA-based content
* An original built-in demo environment for testing the engine without commercial assets

---

## Current Status

NukeHour is currently under active development.

The project is being tested across:

* iPhone
* iPad
* iPadOS
* Apple Silicon development environments

Some features may still be incomplete, experimental, or subject to change.

NukeHour should currently be considered **pre-release software**.

---

## Game Data

NukeHour does **not** distribute commercial game files.

The repository and application are intended to contain only:

* Open-source engine code
* NukeHour-specific platform code
* Original NukeHour assets
* Configuration and compatibility code
* Files that may legally be redistributed

Commercial assets such as original artwork, music, videos, maps, sound effects, or other proprietary game data are not included.

Users are responsible for obtaining and importing any required compatible game data from sources they are legally entitled to use.

---

## Original Demo Content

NukeHour is planned to include a small original RTS demo that can run without importing any commercial game files.

The demo is intended to demonstrate:

* Unit selection
* Touch movement
* Combat
* Pathfinding
* Unit production
* Basic AI
* Map rendering
* Audio
* UI interaction
* General engine performance

All assets created specifically for the NukeHour demo are intended to be original NukeHour content and separate from third-party commercial game assets.

---

## Relationship to OpenRA

NukeHour is based on modified software from the **OpenRA project**.

OpenRA is an open-source real-time strategy game engine developed by the OpenRA developers and contributors.

NukeHour is an **independent project** and is not an official OpenRA release.

It is not endorsed, sponsored, or maintained by the OpenRA project or its contributors.

Original OpenRA project:

https://github.com/OpenRA/OpenRA

---

## OpenRA Credits

NukeHour includes and modifies software originally developed by the OpenRA developers and contributors.

Copyright for original OpenRA code remains with its respective copyright holders.

The original OpenRA contributor information and applicable license notices are preserved in this repository.

See:

* `AUTHORS`
* `COPYING`
* `THIRD_PARTY_LICENSES`
* OpenRA source history

where applicable.

We are grateful to the OpenRA community for creating and maintaining the engine that made this project possible.

---

## License

OpenRA is licensed under the **GNU General Public License version 3 or later (GPLv3+)**.

Code in NukeHour derived from or combined with GPL-covered OpenRA code is distributed under the applicable GPL terms.

The corresponding source code for distributed NukeHour builds is intended to remain available in this repository.

Original artwork, branding, documentation, demo assets, and other materials created specifically for NukeHour may have separate copyright or licensing terms where indicated.

Please review the repository license files before redistributing the project.

---

## Trademark and Copyright Notice

NukeHour is an independent software project.

Third-party trademarks, game names, logos, characters, artwork, music, sound effects, and other copyrighted materials belong to their respective owners.

NukeHour does not claim ownership of third-party commercial game content.

No affiliation with, sponsorship by, or endorsement from any original game publisher, developer, trademark holder, or copyright holder is implied.

---

## Apple Platforms

The project currently targets:

* iOS
* iPadOS

Development focuses on providing a mobile-native RTS experience including:

* Touch selection
* Tap-to-move controls
* Gesture support
* Mobile camera controls
* Adaptive UI scaling
* High-resolution display support
* Apple Silicon optimization
* iPhone and iPad input adaptation

---

## Building

Detailed build instructions will be added as the iOS port stabilizes.

Planned requirements include:

* macOS
* Xcode
* Apple development toolchain
* Required OpenRA dependencies
* Compatible .NET runtime/toolchain
* NukeHour source code

Additional platform-specific setup may be required.

---

## Contributing

NukeHour is still evolving rapidly.

Bug reports, technical discussions, compatibility testing, performance profiling, and code contributions are welcome.

Before contributing substantial changes, please open an issue or discussion so implementation direction can be coordinated.

Contributions involving OpenRA-derived code must remain compatible with the applicable OpenRA/GPL licensing requirements.

---

## Development Philosophy

The project follows several core principles:

**Engine and commercial assets remain separate.**

NukeHour should be usable and testable without bundling proprietary game content.

**Mobile should feel native.**

The goal is not simply to make a desktop interface run on an iPad, but to create controls and UI appropriate for touch devices.

**Compatibility should not come at the expense of legality.**

Commercial game assets should only be supplied by users who are legally entitled to use them.

**Open-source attribution should remain clear.**

The contribution of the OpenRA project and its developers must remain visible and properly credited.

---

## Disclaimer

NukeHour is experimental software provided without warranty.

Users are responsible for ensuring that any game data or third-party content they import is legally obtained and used in accordance with applicable licenses and laws.

NukeHour does not provide, distribute, host, or facilitate downloading proprietary commercial game assets.

---

## Project

**NukeHour**

Independent RTS engine adaptation for iOS and iPadOS.

Built on OpenRA.
Designed for touch.
No commercial game assets included.
