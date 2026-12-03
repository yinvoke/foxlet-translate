<div align="center">

# Foxlet Translate

[简体中文](README.md) · English

**An offline translation library for Android: private, fast, and optimized for ARM mobile processors**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)](#-compatibility)
[![Release](https://img.shields.io/badge/release-v0.5.0-blue)](https://github.com/yinvoke/foxlet-translate/releases/tag/v0.5.0)
[![minSdk](https://img.shields.io/badge/minSdk-28-blue)](#-compatibility)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a-orange)](#-compatibility)

[Download SDK and sample](https://github.com/yinvoke/foxlet-translate/releases/tag/v0.5.0) · [Quick start](docs/getting-started.md#quick-start) · [Language models](docs/supported-models.md#supported-language-models) · [Build](docs/build.md#build) · [Roadmap](#roadmap)

</div>

---

Foxlet Translate brings offline translation to Android apps. Once models are downloaded, text stays on the device. The SDK uses the [Bergamot](https://browser.mt/) engine, Marian inference runtime, and Mozilla models used by Firefox Translations, with a Kotlin API and a ready-to-use AAR.

- **54 languages:** the bundled index covers 106 translation directions. Translate through English for pairs such as Japanese → English → Chinese.
- **An SDK of about 2.8 MB:** models download on demand and are not bundled with the AAR. Integrating the release does not require the NDK or CMake.
- **Optimized for ARM64 phones:** Foxlet automatically selects a CPU kernel and lets you tune threading and model retention for your workload.

[Xunye](https://github.com/yanfan-cn/xunye/releases/tag/v1.0.8) uses Foxlet to translate web pages and novel chapters. [BiBi Keyboard](https://github.com/BryceWG/BiBi-Keyboard/blob/v4.7.0/app/src/main/java/com/brycewg/asrkb/translation/TranslationPipeline.kt) uses it to translate dictated text offline.

**Like Foxlet or find it useful in your project? Give it a ⭐ [on GitHub](https://github.com/yinvoke/foxlet-translate).**

## Documentation

| I want to… | Read |
|---|---|
| Download the AAR, integrate the Kotlin API, and run my first offline translation | [Quick start](docs/getting-started.md#quick-start) |
| Check language pairs, model versions, and download sizes | [Supported language models](docs/supported-models.md#supported-language-models) |
| Build the SDK, sample APK, or host tools from source | [Build](docs/build.md#build) |
| Explore architecture, tests, benchmarks, and releases | [Documentation index](docs/README.md) |

## ✨ Features

Use `Foxlet.models` to manage models and `Foxlet.translator` to translate text.

- **Offline inference:** translation makes no network requests. Network access is used for model downloads and explicit update checks.
- **Mozilla models:** uses official Firefox Translations models (MPL-2.0), with publicly available engine code, models, and training workflow.
- **Model management:** list, delete, and clean up local models; resume downloads, retry transfers, and check for updates.
- **Kotlin suspend API:** batch translation, translation through an intermediate language, and experimental HTML-aware translation.
- **Mobile CPU support:** selects I8MM, DotProd, or NEON kernels according to CPU capabilities.
- **Sentence splitting:** a project-owned UTF-8 scanner prioritizing Chinese, English, Japanese, Korean and Russian, including abbreviations, mixed scripts, quotations and Unicode punctuation. Additional rules cover German, French, Spanish, Portuguese, Italian and Turkish. Custom rules are supported; there is no ssplit-cpp or PCRE2 runtime dependency.
- **Memory management:** int8 embeddings, on-demand loading, idle unloading, confirmed release, and integration with `onTrimMemory`.
- **Threads and scheduling:** a synchronous path for the default single-thread configuration; `Threading.Auto` selects a thread count when the client is created based on device capabilities and the requested workload.

## 🚀 Android optimizations

Optimizations cover compute kernels, inference scheduling, model lifecycle, and build output:

- **ARM kernels:** uses SMMLA on I8MM-capable devices and falls back to ruy SDOT or baseline NEON on other ARM64 devices, including different generations such as Snapdragon 865, 8 Gen 1, and 8 Gen 3.
- **Inference:** int8 embedding/weight paths, small attention matrix optimizations, shortlist and batch-shape tuning; `mini-batch-words` defaults to 512.
- **Low-latency path:** single-thread configurations use BlockingService to reduce dispatch and synchronization overhead. Configurations with two or more threads use parallel workers.
- **Device-aware scheduling:** automatic selection from 1/2/4/6 threads based on memory, low-memory status, and fast-core count, with an explicit override available.
- **Model lifecycle:** lazy loading, idle unloading, release from `onTrimMemory`, and memory tradeoffs for two-model pivot translation.
- **Build and compatibility:** link-time pruning and hidden non-JNI symbols reduce native library size; supports 16 KB pages and ARM64 devices with or without I8MM.

## 📱 Compatibility

| Item | Minimum requirement / compatibility baseline | Recommended |
|---|---|---|
| Android | Android 9 (API 28), minSdk >= 28 | Android 15 (API 35) or later |
| CPU and ABI | 64-bit AArch64 with `arm64-v8a` app support | An I8MM-capable CPU, such as Snapdragon 8 Gen 1 or 8 Gen 3 |
| Total device RAM | >= 4 GB | >= 8 GB; >= 12 GB recommended for multithreaded use |

Release packages contain native libraries for [`arm64-v8a`](https://developer.android.com/ndk/guides/abis#arm64-v8a) only. They target Armv8.x / Armv9 devices with a 64-bit Android application environment. The inference backend does not depend on Google Play services.

### Instruction sets and automatic fallback

| Instruction set / extension | Example instructions | Use | Requirement |
|---|---|---|---|
| AArch64 + NEON / Advanced SIMD | `SMULL`, `SMLAL`, `FMLA` | Basic integer and floating-point operations; baseline ruy kernels | Required compatibility baseline |
| DotProd | `SDOT` | Accelerated int8 dot products in ruy | Optional; detected at runtime |
| I8MM | `SMMLA` | Dedicated int8 matrix multiplication | Optional; detected at runtime |
| SVE / SVE2 / SME / SME2 | — | No dedicated acceleration path yet | Not implemented |

Int8 matrix multiplication chooses kernels in this order: I8MM/SMMLA, ruy/SDOT, then ruy/NEON. See [I8MM dispatch](engine/marian-fork/src/tensors/cpu/ruy_interface.h), [DotProd detection](engine/marian-fork/src/3rd_party/ruy/ruy/cpuinfo.cc), and the [ruy fallback](engine/marian-fork/src/3rd_party/ruy/ruy/ctx.cc).

Armv8.0-A / API 28 is the compatibility target. Android 9 and older devices without DotProd are not covered by the current device measurements. See the [compatibility matrix](docs/smmla-compatibility.md) for tested devices, operating systems, and instruction paths.

### Memory and storage budgets

The PSS figures below are derived from the [existing 0.5.0 measurements](benchmark/data/v0.5.0/README.md), using 200 inputs. Values are the larger of the first/warm peak medians, rounded up; incomplete repeats and sampling cannot establish an upper bound. Validate budgets in the host app.

Runtime memory includes resident models, inference workspaces, caches, tokenization, and output buffers. Peak usage depends on thread count, batch length, and the number of resident models. Total device RAM is hardware capacity; PSS measures process memory; the Java heap limit applies only to the managed heap. Android may reclaim processes under memory pressure; see [Android memory management](https://developer.android.com/topic/performance/memory-management).

<!-- BENCHMARK:MEMORY:BEGIN -->

| Scenario | Measured peak PSS reference | Suggested translation memory budget |
|---|---|---|
| English → Chinese / 1 | ≈ 257 MiB | ≈ 512 MiB |
| Japanese → English → Chinese / 1 | ≈ 356 MiB | ≈ 1 GiB |
| Japanese → English → Chinese / 2 | ≈ 548 MiB | ≈ 2 GiB |

<!-- BENCHMARK:MEMORY:END -->

## 📈 Performance

<!-- BENCHMARK:BEGIN -->

In the [historical Xiaomi 14 native comparison](benchmark/data/v0.3.0/README.md), **v0.1.0 → v0.3.0**, both built in Release mode, showed roughly **100% higher single-thread first-pass throughput** and **40% lower peak RSS**, including changes to default parameters. This descriptive comparison skipped the frequency start gate; it does not measure the full improvement from the early Android app to the current SDK or the advantage over ML Kit. Current-version app measurements are reported below and in the [version report](benchmark/data/v0.5.0/README.md).

### Comparison with Google ML Kit on-device translation

| Item | Configuration |
|---|---|
| Version | Foxlet 0.5.0 |
| Device | Xiaomi 14 |
| Processor | Snapdragon 8 Gen 3 |
| Operating system | Android 16 |
| Benchmark protocol | `android-app-v2` |
| Test configurations | Google ML Kit; Foxlet with 1 / 2 threads |
| Dataset | First 200 FLORES-200 devtest inputs per direction |
| Directions | English → Chinese; Japanese → Chinese |
| Build configuration | Debug benchmark APK; Release-optimized native library |

Existing measurements: 1–2 completed processes per scenario, three passes each. The planned three-process run was not completed; these are reference values, not a passed regression baseline. [Raw data and method](benchmark/data/v0.5.0/README.md).

| Direction / engine / threads | First inputs/s | Warm inputs/s | First PSS MiB | Warm PSS MiB | COMET × 100 |
|---|---:|---:|---:|---:|---:|
| English → Chinese / ML Kit | 16.35 | 14.60 | 181.00 | 191.00 | 72.69 |
| English → Chinese / Foxlet / 1 | 88.24 | 101.41 | 256.90 | 227.30 | 87.27 |
| English → Chinese / Foxlet / 2 | 131.50 | 162.83 | 371.60 | 320.70 | 87.27 |
| Japanese → Chinese / ML Kit | 7.60 | 6.92 | 233.30 | 239.40 | 68.93 |
| Japanese → Chinese / Foxlet / 1 | 41.83 | 36.42† | 355.15 | 331.85 | 86.76 |
| Japanese → Chinese / Foxlet / 2 | 63.63 | 65.52 | 547.35 | 501.70 | 86.76 |

First-pass timing includes engine/model creation. **PSS (Proportional Set Size)** is the physical memory private to a process plus its proportional share of shared memory. **First/warm PSS** are medians of per-process sampled peaks during the first pass / subsequent two passes, including JVM, UI and native memory, sampled every 250 ms. COMET is a quality score, not an accuracy percentage. † Range / median exceeds 10%; incomplete repeats cannot establish stability.

**Two threads are usually recommended**, balancing speed and memory; use one when memory is tight. Further threads generally bring diminishing returns and more memory/scheduling overhead.

| Direction | 4 threads, estimated | 6 threads, estimated |
|---|---:|---:|
| English → Chinese | ≈ 234 inputs/s | ≈ 273 inputs/s |
| Japanese → Chinese | ≈ 109 inputs/s | ≈ 140 inputs/s |

These are **rough estimates, not measurements**, extrapolated from 1/2-thread warm times. Additional bandwidth, scheduling and thermal costs are excluded; see the [source calculations](benchmark/data/v0.5.0/derived/summary.json). They are not performance guarantees.

<!-- BENCHMARK:END -->

## 📁 Repository layout

```text
foxlet/        Android library and Kotlin API
native/        Project-owned C++: jni/ bridge, sentence/ UTF-8 scanner and locale rules
engine/        Bergamot / Marian engine and third-party components
patches/       Retained upstream patches and migration index
sdk-example/   Minimal AAR consumer and offline translation demo
benchmark/     app/ internal benchmark app with evaluation data, data/ versioned benchmarks
tools/         Build, test, and performance tools
docs/          Integration, architecture, and development guides
registry.json  Mozilla model download index
```

Tools and the benchmark app are not included in the AAR. See [architecture](docs/architecture.md) for module responsibilities and upstream maintenance.

## ⚠️ Scope and limitations

- See [compatibility](#-compatibility) for runtime targets, optional instructions, recommended hardware, and tested coverage.
- Native libraries support 4 KB / 16 KB pages. The host APK packaging and its other native dependencies must also meet the [16 KB page-size requirements](https://developer.android.com/guide/practices/page-sizes).

## Roadmap

- [ ] Improve HTML translation support (currently experimental).
- [ ] Add acceleration for ARM SME2.

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for issue reporting, pull requests, development conventions, and upstream patch maintenance.

## 📦 Libraries, third-party components, and models

Original project code is licensed under [MIT](LICENSE). Modifications to imported code remain subject to their upstream licenses. See [NOTICE](NOTICE) and the individual vendor license files for attribution and scope. AAR packages include license texts and corresponding source-access information.

### Engine and runtime

- [Bergamot translator](https://github.com/mozilla/translations): the Mozilla Firefox local translation engine, MPL-2.0. This project adapts its `inference/` code for Android/ARM.
- [Marian NMT](https://github.com/marian-nmt/marian): C++ neural machine translation runtime, MIT; this repository uses the fork maintained with Bergamot.
- [ruy](https://github.com/google/ruy): ARM CPU matrix multiplication backend, Apache-2.0, providing SDOT and baseline NEON kernels.
- [SentencePiece](https://github.com/google/sentencepiece): tokenizer and vocabulary processing, Apache-2.0.
- [Unicode](https://www.unicode.org/license.txt): sentence property data under Unicode-3.0; original sentence-scanner code under MIT.
- cpuinfo, zlib, pathie-cpp, the faiss subset, and `half_float`: distributed under the BSD/MIT/Apache or other licenses included in their respective directories.

### Android dependencies and benchmarking tools

- [Kotlin Coroutines](https://github.com/Kotlin/kotlinx.coroutines): coroutine scheduling for the Android suspend API, Apache-2.0.
- [Google ML Kit Translate](https://developers.google.com/ml-kit/language/translation): used for comparison in the `benchmark/app/` benchmark app under its own terms; not an SDK runtime dependency.
- [FLORES-200](https://github.com/facebookresearch/flores): evaluation data only, CC-BY-SA 4.0, excluded from the SDK AAR and demo APK. See [benchmark attribution](benchmark/data/CITATION.md) for provenance and the NLLB 2022 citation.

### Translation models

Models come from Mozilla Firefox Remote Settings. File metadata and SHA-256 hashes are recorded in the [model index](registry.json). Models in the current bundled index are licensed under MPL-2.0. Applications may download models through the SDK or provide model files. See [getting started](docs/getting-started.md) for model management, integrity checks, and update configuration.

## 📄 License

Original repository code is **MIT**. Modifications to third-party files retain their original licenses. Components bundled in `engine/` are distributed under their own licenses, including MPL-2.0 for the Bergamot translation layer. See [NOTICE](NOTICE) and vendor LICENSE files. Official Mozilla models are MPL-2.0; evaluation datasets such as FLORES-200 retain their separate licenses.

---

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=yinvoke/foxlet-translate&type=Date)](https://www.star-history.com/#yinvoke/foxlet-translate&Date)

</div>
