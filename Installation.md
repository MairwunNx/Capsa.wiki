# Installation

You add one or two Capsa modules to a module of your Gradle build, and its screens run on Android, iOS, macOS, and the desktop.

> **Requirements:** Kotlin 2.4, Android API 23, JDK 17, iOS 15, macOS 12 on Apple Silicon. No `js` or `wasmJs` targets. [Requirements](Requirements) has the details.

[![Maven Central](https://img.shields.io/maven-central/v/com.mairwunnx.capsa/capsa-bom)](https://central.sonatype.com/artifact/com.mairwunnx.capsa/capsa-bom)

## Pick the modules

Every module shares one version, and `capsa-bom` keeps them in line.

| Module | Add it when |
|---|---|
| `capsa-compose` | Your screens are in Compose. It brings `rememberCapsa`, `CollectEffects`, and `Slot`, plus `capsa-host` and `capsa-core` |
| `capsa-viewmodel` | A screen runs on `CapsaViewModel`, an AndroidX `ViewModel`. A SwiftUI host needs only this one |
| `capsa-core` | A module holds capabilities only, without a host |
| `capsa-test` | Always, in the test source set: `capsaHarness` and `replay` |
| `capsa-bom` | Always: it aligns the versions of the modules above |

`capsa-host` holds what both hosts share, such as `Capsa.failFast` and `SliceSaver`. The hosts bring it, so you never add it yourself. The two hosts don’t depend on each other: a screen on `rememberCapsa` doesn’t pull `CapsaViewModel`. [Hosting](Hosting) helps you choose.

## The version catalog

Put the version and the modules into `gradle/libs.versions.toml`. The BOM carries the version, so the modules need none:

```toml
[versions]
capsa = "0.99.0" # the latest release is on the badge above

[libraries]
capsa-bom = { module = "com.mairwunnx.capsa:capsa-bom", version.ref = "capsa" }
capsa-core = { module = "com.mairwunnx.capsa:capsa-core" }
capsa-viewmodel = { module = "com.mairwunnx.capsa:capsa-viewmodel" }
capsa-compose = { module = "com.mairwunnx.capsa:capsa-compose" }
capsa-test = { module = "com.mairwunnx.capsa:capsa-test" }
```

## The module

A Kotlin Multiplatform module adds the BOM and the modules to its source sets:

```kotlin
// build.gradle.kts of the module with the screens
plugins {
    // Only if a screen keeps slices through the death of the process with installSaved: the snapshots are @Serializable.
    id("org.jetbrains.kotlin.plugin.serialization")
}

kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation(project.dependencies.platform(libs.capsa.bom))
            implementation(libs.capsa.compose)
            implementation(libs.capsa.viewmodel) // only for screens on CapsaViewModel
        }
        commonTest.dependencies {
            implementation(libs.capsa.test)
        }
    }
}
```

An Android-only module takes the same modules in the usual block:

```kotlin
dependencies {
    implementation(platform(libs.capsa.bom))
    implementation(libs.capsa.compose)
    testImplementation(libs.capsa.test)
}
```

Without a version catalog, write the coordinates as strings: `implementation(project.dependencies.platform("com.mairwunnx.capsa:capsa-bom:0.99.0"))` and `implementation("com.mairwunnx.capsa:capsa-compose")`.

## Targets

Capsa publishes Android, `jvm`, `iosArm64`, `iosSimulatorArm64`, and `macosArm64`. A module can take Capsa in `commonMain` when all its targets are on this list. [Requirements](Requirements#targets) says why the others are missing.

### A module that also builds for the web

The Kotlin Multiplatform wizard adds `js` and `wasmJs` to a new project. Keep them, and give Capsa a source set of its own that every target but the web shares:

```kotlin
// build.gradle.kts of a module with js or wasmJs
import org.jetbrains.kotlin.gradle.plugin.KotlinPlatformType

kotlin {
    // Every target but the web: Android, iOS, macOS, and the JVM.
    applyDefaultHierarchyTemplate {
        common {
            group("capsa") {
                withCompilations { it.platformType != KotlinPlatformType.js && it.platformType != KotlinPlatformType.wasm }
            }
        }
    }
    sourceSets {
        getByName("capsaMain").dependencies {
            implementation(project.dependencies.platform(libs.capsa.bom))
            implementation(libs.capsa.compose)
        }
        getByName("capsaTest").dependencies { implementation(libs.capsa.test) }
    }
}
```

The screens on Capsa live in `src/capsaMain`. The web app keeps its own screens in `commonMain` or `webMain`.

## iOS

Capsa reaches iOS through Kotlin Multiplatform, with no CocoaPods or Swift package of its own. The shared module builds a framework with your screens and capabilities, and Xcode links it as in any Kotlin Multiplatform project.

- **Compose Multiplatform** screens run on iOS as they are, on either host.
- **SwiftUI** screens use `CapsaViewModel` from `capsa-viewmodel`. [Hosting](Hosting#swiftui) shows what the Swift side does.

## The desktop

On the JVM, `capsa-compose` brings `kotlinx-coroutines-swing` at runtime, so decisions run on the Swing event thread. A desktop app with `capsa-viewmodel` and no Compose adds `kotlinx-coroutines-swing` itself: without a main dispatcher, decisions run on `Dispatchers.Default`.

## Android release builds

`capsa-core` ships R8 rules that keep the class names of facts and effects. So the history in a crash report reads `LikeClicked`, not `a.b`, and you add no rules of your own.

## Next

Build your first screen: [Getting started](Getting-started).
