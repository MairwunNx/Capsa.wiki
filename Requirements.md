# Requirements

The minimum versions Capsa needs, the targets it publishes, and where each bar comes from.

## Minimum versions

| What | Minimum | Where it comes from |
|---|---|---|
| Kotlin | 2.4 | Capsa builds with Kotlin 2.4.21. Its API uses context parameters, which are stable since Kotlin 2.4 |
| Android | API 23, Android 6.0 | Every Android module sets `minSdk = 23`: the Compose runtime and AndroidX lifecycle that Capsa builds on don’t go lower |
| JVM | 17 | Capsa compiles to Java 17 bytecode, the version Android Gradle Plugin 9.5 asks for. The desktop needs JDK 17 or newer |
| iOS | 15.0 | Kotlin/Native 2.4 links `iosArm64` and `iosSimulatorArm64` for iOS 15.0 and later by default. Compose Multiplatform 1.12.2 alone would allow iOS 14 |
| macOS | 12.0, or 13 with `capsa-compose` | Kotlin/Native 2.4 links `macosArm64` for macOS 12.0 and later. Compose Multiplatform 1.12.2 needs macOS 13 |
| Compose Multiplatform | 1.12.2 | `capsa-compose` builds against it and against AndroidX lifecycle 2.11.0. Use these versions or newer |

Capsa sets no iOS or macOS deployment target of its own. The demo app’s `IPHONEOS_DEPLOYMENT_TARGET = 18.5` is its own choice, and your app doesn’t need it. Sources: [Kotlin/Native target support](https://kotlinlang.org/docs/native-target-support.html) and [Compose Multiplatform compatibility](https://kotlinlang.org/docs/multiplatform/compose-compatibility-and-versioning.html).

## Targets

| Target | Supported |
|---|---|
| Android | ✅ |
| `jvm`, the desktop included | ✅ |
| `iosArm64`, `iosSimulatorArm64` | ✅ |
| `macosArm64` | ✅ |
| `iosX64`, `macosX64` | ❌ AndroidX lifecycle and the Compose runtime don’t publish `iosX64`, and Kotlin 2.4 deprecates `macosX64` |
| `js`, `wasmJs` | ❌ |

A module with `js` or `wasmJs`, as the Kotlin Multiplatform wizard creates, can’t take Capsa in `commonMain`. Put Capsa into a source set of the supported targets, as [Installation](Installation#a-module-that-also-builds-for-the-web) shows. The `capsa-setup` command of the [agent plugin](AI-agents) suggests the same.
