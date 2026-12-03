# 构建 / Build

[简体中文](#构建) · [English](#build)

## 构建

Android AAR 可通过 NDK 在 ARM 或 x86_64 主机交叉编译；主机 smoke CLI
仅支持 ARM（Apple Silicon / ARM Linux）。本仓库的构建工具链为：
JDK 17、Android SDK 36（`compileSdk = 36`）、NDK 29.0.13113456、CMake 3.31.6，
以及仓库 Gradle Wrapper 9.7.1、AGP 9.3.1、Kotlin 2.4.10。

直接集成发行 AAR 无需安装 NDK / CMake；宿主需显式声明协程依赖，推荐版本为
`kotlinx-coroutines-android:1.10.2`。最低运行系统版本由 `minSdk` 指定，
`targetSdk` 由宿主应用配置；Android 版本与 API level 对照见
[Android 官方说明](https://developer.android.com/guide/topics/manifest/uses-sdk-element#ApiLevels)。

```bash
./gradlew :foxlet:assembleRelease    # SDK AAR
./gradlew :sdk-example:assembleRelease             # SDK 示例（消费 AAR，开启 R8）
./gradlew :benchmark-app:assembleDebug             # 基准 app（含评测数据）
cmake -B build-host -DCMAKE_BUILD_TYPE=Release \
  -DCOMPILE_TESTS=OFF && cmake --build build-host --target smoke   # 主机 CLI
```

设备基准结果以 JSON 保存于 app files 目录，包含各阶段内存与 CPU 曲线：

```bash
adb shell am start -n io.github.yinvoker.foxlet.bench/.MainActivity \
  --ez autorun true --ei threads 2
```

源码构建的 AAR 位于 `foxlet/build/outputs/aar/`，文件名为 `foxlet-release.aar`，与上面下载的版本化文件名不同。SDK 示例 APK 位于 `sdk-example/build/outputs/apk/release/sdk-example-release.apk`。

环境配置、SMMLA 测试与设备基准方法见 [构建、测试与基准](benchmarking.md)。

## Build

The Android AAR can be cross-compiled with the NDK on ARM or x86_64 hosts. The host smoke CLI requires ARM (Apple Silicon / ARM Linux). The repository uses JDK 17, Android SDK 36 (`compileSdk = 36`), NDK 29.0.13113456, CMake 3.31.6, Gradle Wrapper 9.7.1, AGP 9.3.1, and Kotlin 2.4.10.

Integrating a release AAR does not require the NDK / CMake. Declare the coroutine dependency explicitly (`kotlinx-coroutines-android:1.10.2`). The minimum runtime version is determined by `minSdk`; the host app selects its own `targetSdk`. See the [Android version and API-level reference](https://developer.android.com/guide/topics/manifest/uses-sdk-element#ApiLevels).

```bash
./gradlew :foxlet:assembleRelease    # SDK AAR
./gradlew :sdk-example:assembleRelease             # Demo consuming the AAR, with R8
./gradlew :benchmark-app:assembleDebug             # Benchmark app with evaluation data
cmake -B build-host -DCMAKE_BUILD_TYPE=Release \
  -DCOMPILE_TESTS=OFF && cmake --build build-host --target smoke   # Host CLI
```

Device benchmark results are saved as JSON in the app's files directory, including memory and CPU measurements for each stage:

```bash
adb shell am start -n io.github.yinvoker.foxlet.bench/.MainActivity \
  --ez autorun true --ei threads 2
```

The source-built AAR is `foxlet/build/outputs/aar/foxlet-release.aar`; its name differs from the versioned release download. The demo APK is at `sdk-example/build/outputs/apk/release/sdk-example-release.apk`.

See [building and benchmarking](benchmarking.md) for environment setup, SMMLA tests, and device benchmarks.
