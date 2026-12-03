<div align="center">

# Foxlet Translate

简体中文 · [English](README.en.md)

**面向 Android 的高性能本地翻译库：离线、隐私友好、针对 ARM 移动芯片优化**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)](#-兼容配置)
[![Release](https://img.shields.io/badge/release-v0.5.0-blue)](https://github.com/yinvoke/foxlet-translate/releases/tag/v0.5.0)
[![minSdk](https://img.shields.io/badge/minSdk-28-blue)](#-兼容配置)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a-orange)](#-兼容配置)

[下载 SDK 与示例](https://github.com/yinvoke/foxlet-translate/releases/tag/v0.5.0) · [快速开始](docs/getting-started.md) · [语言模型](docs/supported-models.md) · [构建](docs/build.md) · [Roadmap](#roadmap)

</div>

---

Foxlet Translate 给 Android 应用加上离线翻译。下载模型后，文本始终留在设备上。SDK 基于 Firefox Translations 使用的 [Bergamot](https://browser.mt/) 引擎、Marian 推理运行时和 Mozilla 模型，提供 Kotlin API 和可直接集成的 AAR。

- **54 种语言**：内置索引覆盖 106 个翻译语向，支持通过英语中转，例如日语 → 英语 → 中文。
- **约 2.8 MB 的 SDK**：模型按需下载，不随 AAR 打包。集成发行版无需安装 NDK 或 CMake。
- **为 ARM64 手机优化**：根据 CPU 能力自动选择推理内核，可按场景调整线程和模型驻留策略。

[巡页](https://github.com/yanfan-cn/xunye/releases/tag/v1.0.8) 用 Foxlet 翻译网页和小说章节；[说点啥](https://github.com/BryceWG/BiBi-Keyboard/blob/v4.7.0/app/src/main/java/com/brycewg/asrkb/translation/TranslationPipeline.kt) 用它在手机上离线翻译语音转写的文本。

**觉得 Foxlet 不错或对你的项目有帮助？欢迎在 [GitHub 点个 ⭐ Star](https://github.com/yinvoke/foxlet-translate)。**

## 文档入口

| 想做什么 | 去哪里 |
|---|---|
| 下载 AAR、接入 Kotlin API、跑通第一次离线翻译 | [快速开始](docs/getting-started.md) |
| 查看支持的语向、模型版本和下载大小 | [支持的语言模型](docs/supported-models.md) |
| 从源码构建 SDK、示例 APK 或主机工具 | [构建](docs/build.md) |
| 查阅架构、测试、基准和发布说明 | [文档索引](docs/README.md) |

## ✨ 特性

SDK 通过 `Foxlet.models` 管理模型，通过 `Foxlet.translator` 执行翻译。

- **离线推理**：翻译全程无网络请求，联网仅用于模型下载与显式更新检查。
- **Mozilla 模型**：使用 Firefox Translations 官方模型（MPL-2.0），引擎、模型与训练流程公开。
- **模型管理**：本地模型枚举、删除与清理，支持断点续传、重试和更新检测。
- **Kotlin suspend API**：支持批量翻译、pivot 中转和 HTML 感知翻译（实验性）。
- **移动端适配**：按 CPU 能力选择 I8MM、DotProd 或 NEON 内核。
- **分句处理**：自研 UTF-8 分句器，优先验证中、英、日、韩、俄，处理常用缩写、混合文本、引号和 Unicode 句末标点；另有德、法、西、葡、意、土规则。支持自定义规则，不依赖 ssplit-cpp / PCRE2。
- **内存管理**：int8 embedding、模型按需加载、空闲自动卸载与释放确认，支持通过 `onTrimMemory` 触发释放。
- **线程与调度**：默认单线程使用同步路径；`Threading.Auto` 按设备能力和指定工作负载在创建客户端时确定线程数。

## 🚀 Android 性能优化

优化覆盖计算内核、推理调度、模型生命周期和构建产物：

- **ARM 内核适配**：支持具备 I8MM 的设备使用 SMMLA，其他 ARM64 设备自动回退到 ruy 的 SDOT 或普通 NEON 内核，覆盖骁龙 865、8 Gen 1、8 Gen 3 等不同代际。
- **推理计算优化**：使用 int8 embedding/权重路径，优化 Attention 小矩阵计算、shortlist 和 batch 形状，默认 `mini-batch-words` 为 512。
- **低延迟路径**：单线程配置使用 BlockingService，减少 worker 派发和同步开销；配置两个及以上线程时使用并行 worker。
- **设备感知调度**：根据内存、低内存标记和快核数量，在 1/2/4/6 个线程档位中自动选择，并支持显式覆盖。
- **内存生命周期**：模型按需加载，支持空闲自动卸载、`onTrimMemory` 主动释放和双模型 pivot 的内存权衡。
- **构建与兼容性**：通过链接裁剪与非 JNI 符号隐藏减小原生库体积，支持 16 KB page size，兼容具备和不具备 I8MM 的 ARM64 设备。

## 📱 兼容配置

| 项目 | 最低要求 / 兼容基线 | 推荐配置 |
|---|---|---|
| Android 系统 | Android 9（API 28），minSdk >= 28 | Android 15（API 35）及以上 |
| CPU 与 ABI | 64 位 AArch64，系统支持 `arm64-v8a` 应用 | 支持 I8MM 的 CPU，例如骁龙 8 Gen 1、骁龙 8 Gen 3 |
| 设备总 RAM | >= 4 GB | >= 8 GB；多线程使用推荐 >= 12 GB |

发行包仅包含 [`arm64-v8a`](https://developer.android.com/ndk/guides/abis#arm64-v8a) 原生库，支持采用该 ABI 的 Armv8.x / Armv9 设备，要求 64 位 Android 应用运行环境。推理后端无 Google Play 服务依赖。

### 指令集与自动回退

| 指令集 / 扩展 | 代表指令 | 用途 | 要求 |
|---|---|---|---|
| AArch64 + NEON / Advanced SIMD | `SMULL`、`SMLAL`、`FMLA` | 基础整数、浮点运算及普通 ruy 内核 | 必需，最低设计基线 |
| DotProd | `SDOT` | ruy 的 int8 点积加速 | 可选，按运行时 CPU 能力启用 |
| I8MM | `SMMLA` | 专用 int8 矩阵乘内核 | 可选，按运行时 CPU 能力启用 |
| SVE / SVE2 / SME / SME2 | — | 当前无专用加速路径 | 暂未实现 |

int8 矩阵乘根据 CPU 报告的能力选择内核，优先级为 I8MM / SMMLA、ruy / SDOT、ruy / NEON。实现见 [I8MM 分派](engine/marian-fork/src/tensors/cpu/ruy_interface.h)、[DotProd 检测](engine/marian-fork/src/3rd_party/ruy/ruy/cpuinfo.cc)和 [ruy 回退路径](engine/marian-fork/src/3rd_party/ruy/ruy/ctx.cc)。

Armv8.0-A / API 28 为兼容目标；Android 9 和无 DotProd 的旧设备不在现有实测覆盖范围内。具体设备、系统与指令路径见 [兼容性清单](docs/smmla-compatibility.md)。

### 内存与存储预算

运行内存包括模型驻留、推理工作区、缓存、分词及输出缓冲，峰值取决于线程数、批量长度和同时驻留的模型数。设备总 RAM 表示硬件容量，PSS 衡量进程内存占用，Java 堆上限仅约束托管堆。系统内存压力可能导致进程被回收，参见 [Android 进程内存说明](https://developer.android.com/topic/performance/memory-management)。

<!-- BENCHMARK:MEMORY:BEGIN -->

| 场景 | 进程峰值 PSS 参考 | 翻译场景内存预算建议 |
|---|---|---|
| 英→中 / 1 | ≈ 257 MiB | ≈ 512 MiB |
| 日→英→中 / 1 | ≈ 356 MiB | ≈ 1 GiB |
| 日→英→中 / 2 | ≈ 548 MiB | ≈ 2 GiB |

<!-- BENCHMARK:MEMORY:END -->

## 📈 性能表现

<!-- BENCHMARK:BEGIN -->

[小米 14 历史原生对照](benchmark/data/v0.3.0/README.md)中，**v0.1.0 → v0.3.0** 均使用 Release 构建，默认单线程首次翻译速度约提升 **100%**、峰值 RSS 约降低 **40%**，其中包含默认参数变化。该组为跳过频率起跑门槛的参考测量；上述数字不表示早期 Android App 到当前 SDK 的全部改善，也不表示相对 ML Kit 的提升。当前版本的 App 实测见下表及[版本报告](benchmark/data/v0.5.0/README.md)。

### 与 Google ML Kit 端侧翻译对比

| 项目 | 配置 |
|---|---|
| 测试版本 | Foxlet 0.5.0 |
| 设备 | 小米 14 |
| 处理器 | 骁龙 8 Gen 3 |
| 操作系统 | Android 16 |
| 基准协议 | `android-app-v2` |
| 测试配置 | Google ML Kit；Foxlet 单线程 / 双线程 |
| 测试语料 | FLORES-200 devtest，每个语向前 200 条源文 |
| 测试语向 | 英→中、日→中 |
| 构建配置 | Debug 基准 APK，原生库使用 Release 优化 |

已归档测量中，每场景完成 1–2 个独立进程、每进程三遍，原定三轮尚未完成；以下为参考实测，不代表回归基线验收通过。[原始数据与方法](benchmark/data/v0.5.0/README.md)。

| 语向 / 引擎 / 线程 | 首次速度（条/秒） | 热态速度（条/秒） | 首次 PSS MiB | 热态 PSS MiB | COMET × 100 |
|---|---:|---:|---:|---:|---:|
| 英→中 / ML Kit | 16.35 | 14.60 | 181.00 | 191.00 | 72.69 |
| 英→中 / Foxlet / 1 | 88.24 | 101.41 | 256.90 | 227.30 | 87.27 |
| 英→中 / Foxlet / 2 | 131.50 | 162.83 | 371.60 | 320.70 | 87.27 |
| 日→中 / ML Kit | 7.60 | 6.92 | 233.30 | 239.40 | 68.93 |
| 日→中 / Foxlet / 1 | 41.83 | 36.42† | 355.15 | 331.85 | 86.76 |
| 日→中 / Foxlet / 2 | 63.63 | 65.52 | 547.35 | 501.70 | 86.76 |

首次计时包含引擎/模型创建。**PSS（Proportional Set Size，按比例分摊的物理内存）**是进程独占的物理内存，加上按比例分摊的共享内存。**首次 PSS / 热态 PSS**分别取各进程首遍 / 后两遍翻译期间的峰值，再计算中位数；包含 JVM、UI 和原生库，每 250 ms 采样。COMET 是质量评分，不是准确率百分比。† 已测进程的极差 / 中位数超过 10%；轮次不足时不能据此判定稳定性。

**通常推荐双线程**，兼顾速度和内存；内存紧张时选单线程。继续增加线程通常收益边际递减，并增加内存和调度开销。

| 语向 | 4 线程预估 | 6 线程预估 |
|---|---:|---:|
| 英→中 | ≈ 234 条/秒 | ≈ 273 条/秒 |
| 日→中 | ≈ 109 条/秒 | ≈ 140 条/秒 |

四、六线程为**粗略预估，未经实测**，按单、双线程热态耗时外推，未计入额外带宽竞争、调度和发热成本；[计算依据](benchmark/data/v0.5.0/derived/summary.json)已公开，不作为性能承诺。

<!-- BENCHMARK:END -->

## 📁 仓库结构

```
foxlet/        Android 库与 Kotlin API
native/        自有 C++：jni/ 适配层、sentence/ UTF-8 分句器与编译期语言规则
engine/        Bergamot / Marian 引擎与第三方组件
patches/       保留的上游改动补丁与迁移索引
sdk-example/   最小 SDK 消费与离线翻译演示
benchmark/     app/ 内部基准测试 app（含评测数据）、data/ 版本基准与原始数据
tools/         构建、测试与性能分析工具
docs/          集成、架构与开发文档
registry.json  Mozilla 模型下载索引
```

工具和基准 app 不会打包进 AAR。模块职责与上游维护方式见[代码结构与运行时架构](docs/architecture.md)。

## ⚠️ 范围与限制

- 最低运行目标、可选指令集、推荐配置与实测边界见 [兼容配置](#-兼容配置)。
- 随包原生库支持 4 KB / 16 KB page size；宿主 APK 的打包方式及其他原生依赖也需满足
  [16 KB 页面兼容要求](https://developer.android.com/guide/practices/page-sizes)。

## Roadmap

- [ ] 完善 HTML 翻译支持（目前为实验性功能）。
- [ ] 增加 ARM SME2 指令集加速。

## 🤝 参与贡献

问题反馈、Pull Request、开发规范及上游补丁维护约定见 [贡献指南](CONTRIBUTING.md)。

## 📦 库、第三方组件与模型

本项目原创代码及其修改按 [MIT](LICENSE) 许可发布；对引入代码的修改沿用相应
上游许可证。来源与许可范围见 [NOTICE](NOTICE) 和各 vendor 目录中的许可文件。
AAR 内附带许可文本及对应源码取得说明。

### 引擎与运行时

- [Bergamot translator](https://github.com/mozilla/translations)：Mozilla Firefox 本地翻译引擎，MPL-2.0；本项目使用其 `inference/` 代码并做 Android/ARM 适配。
- [Marian NMT](https://github.com/marian-nmt/marian)：C++ 神经机器翻译运行时，MIT；本仓库使用 Bergamot 维护的 fork。
- [ruy](https://github.com/google/ruy)：ARM CPU 矩阵乘后端，Apache-2.0；提供 SDOT 和普通 NEON 内核。
- [SentencePiece](https://github.com/google/sentencepiece)：模型分词与词表处理，Apache-2.0。
- [Unicode](https://www.unicode.org/license.txt)：分句属性数据采用 Unicode-3.0 许可；自有分句代码按 MIT 发布。
- cpuinfo、zlib、pathie-cpp、faiss 子集和 `half_float`：分别按各自目录中的 BSD/MIT/Apache 或其他许可分发。

### Android 依赖与基准工具

- [Kotlin Coroutines](https://github.com/Kotlin/kotlinx.coroutines)：Android suspend API 的协程调度，Apache-2.0。
- [Google ML Kit Translate](https://developers.google.com/ml-kit/language/translation)：用于 `benchmark/app/` 基准 app 的对比评测，按其自身服务条款使用；不属于 SDK 运行时依赖。
- [FLORES-200](https://github.com/facebookresearch/flores)：仅用于评测，采用 CC-BY-SA 4.0，不包含在 SDK AAR 或 SDK 示例 APK 中。源码评测数据保留[出处和 NLLB 2022 引用](benchmark/data/CITATION.md)。

### 翻译模型

模型来自 Mozilla Firefox Remote Settings，文件信息及 SHA-256 见 [模型索引](registry.json)。模型按对应发布许可分发，当前内置索引中的模型采用 MPL-2.0。应用通过 SDK 下载模型或预置模型文件；模型管理、完整性校验和更新配置见 [接入指南](docs/getting-started.md)。

## 📄 许可

本仓库原创代码为 **MIT**，对第三方文件的修改仍遵守其原许可。
`engine/` 内捆绑的第三方组件各按其自身许可分发(含 MPL-2.0 的
Bergamot 翻译层文件),见 [NOTICE](NOTICE) 与各 vendor 目录内的
LICENSE 文件。模型为 Mozilla 官方发布，MPL-2.0。FLORES-200 等评测数据独立遵守数据许可。

---

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=yinvoke/foxlet-translate&type=Date)](https://www.star-history.com/#yinvoke/foxlet-translate&Date)

</div>
