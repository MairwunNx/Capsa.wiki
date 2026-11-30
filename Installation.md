# Installation

Add the BOM and one host module to your Gradle build. Capsa runs on Android, iOS, macOS, and the JVM.

[![Maven Central](https://img.shields.io/maven-central/v/com.mairwunnx.capsa/capsa-bom)](https://central.sonatype.com/artifact/com.mairwunnx.capsa/capsa-bom)

## Add Capsa

Put the version and the modules into `gradle/libs.versions.toml`. The BOM carries the version, so the modules need none:

```toml
[versions]
capsa = "0.99.0" # the latest release is on the badge above

[libraries]
capsa-bom = { module = "com.mairwunnx.capsa:capsa-bom", version.ref = "capsa" }
capsa-compose = { module = "com.mairwunnx.capsa:capsa-compose" }
capsa-test = { module = "com.mairwunnx.capsa:capsa-test" }
```

Then add them to the module with your screens:

```kotlin
// build.gradle.kts
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation(project.dependencies.platform(libs.capsa.bom))
            implementation(libs.capsa.compose)
        }
        commonTest.dependencies {
            implementation(libs.capsa.test)
        }
    }
}
```

That’s all. Build your first screen in [Getting started](Getting-started).

Capsa needs Kotlin 2.4 and runs on Android API 23, JDK 17, iOS 15, and macOS 12 on Apple Silicon, with no web targets. [Requirements](Requirements) has the details.

## Pick the modules

Every module shares one version, and `capsa-bom` keeps them in line.

| Module | Add it when |
|---|---|
| `capsa-bom` | Always: it aligns the versions of the modules below |
| `capsa-compose` | Your screens are in Compose. It brings `rememberCapsa`, `CollectEffects`, and `Slot`, plus `capsa-host` and `capsa-core` |
| `capsa-viewmodel` | Your screens keep their logic in a `CapsaViewModel`, an AndroidX `ViewModel`. A SwiftUI host needs only this one |
| `capsa-core` | A module holds capabilities only, without a host |
| `capsa-test` | Always, in the test source set: `capsaHarness` and `replay` |
| `capsa-viewmodel-test` | Your tests create a `CapsaViewModel`, in the test source set: `capsaViewModel` and `collectAsScreen` |
| `capsa-detekt` | Your project runs detekt 2, see [Lint with detekt](#lint-with-detekt) |

Each one goes into the catalog the same way, without a version:

```toml
capsa-core = { module = "com.mairwunnx.capsa:capsa-core" }
capsa-viewmodel = { module = "com.mairwunnx.capsa:capsa-viewmodel" }
capsa-viewmodel-test = { module = "com.mairwunnx.capsa:capsa-viewmodel-test" }
capsa-detekt = { module = "com.mairwunnx.capsa:capsa-detekt" }
```

The two hosts don’t depend on each other: a screen on `rememberCapsa` doesn’t pull `CapsaViewModel`. [Hosting](Hosting) helps you choose. Both bring `capsa-host` with what they share, such as `Capsa.failFast` and `SliceSaver`, so you never add it yourself.

## Other setups

- **`CapsaViewModel` in Compose.** A composable creates it with `viewModel { }` from `org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose`. Capsa doesn’t bring it: add it with the lifecycle version of your Compose Multiplatform.
- **Saved state.** A screen that keeps slices through the death of the process with `installSaved` needs the `org.jetbrains.kotlin.plugin.serialization` plugin: the snapshots are `@Serializable`.
- **Without a version catalog**, write the coordinates as strings: `implementation(project.dependencies.platform("com.mairwunnx.capsa:capsa-bom:0.99.0"))` and `implementation("com.mairwunnx.capsa:capsa-compose")`.
- **An Android-only module** takes the same modules in the usual block:

```kotlin
dependencies {
    implementation(platform(libs.capsa.bom))
    implementation(libs.capsa.compose)
    testImplementation(libs.capsa.test)
}
```

## Lint with detekt

`capsa-detekt` adds the rule set `capsa` to detekt 2. It reports the mistakes that compile but break a screen:

| Rule | What it reports |
|---|---|
| `FactWithoutData` | An intent, a signal, or an effect that isn’t a `data class` or a `data object`: the journal and crash reports can’t print it, see [Readable facts](Errors-and-crash-free-release#readable-facts) |
| `DecisionWithPositionalArguments` | A `Decision(…)` with an argument by position, see [Decisions](Capabilities-and-slices#decisions) |
| `EagerStateInHost` | `stateIn` or `shareIn` with `Eagerly` or `Lazily` inside a host: the runtime counts the screen as visible whenever the app is in the foreground, on the back stack too, see [Streams](Streams#a-collector-inside-the-host) |
| `AdvanceUntilIdleWithHarness` | `advanceUntilIdle()` in a test with `capsaHarness`: it skips `backgroundScope`, where the runtime runs, so it handles no facts, see [Testing](Testing#the-trap-advanceuntilidle) |

Add it to every module that detekt checks:

```kotlin
dependencies {
    detektPlugins(platform(libs.capsa.bom))
    detektPlugins(libs.capsa.detekt)
}
```

Every rule is on by default. To turn one off, name it in your detekt config:

```yaml
capsa:
  EagerStateInHost:
    active: false
```

Detekt 1.x can’t load the rules. They read the code without types, one file at a time, so they run in every source set, the iOS ones included. A fact whose sealed interface lives in another file escapes `FactWithoutData`, and the debug build still catches it at run time.

## A module that also builds for the web

Capsa has no `js` or `wasmJs` targets, see [Requirements](Requirements#targets). The Kotlin Multiplatform wizard adds them to a new project, so a module with them can’t take Capsa in `commonMain`. Keep them, and give Capsa a source set of its own that every target but the web shares:

```kotlin
// build.gradle.kts of a module with js or wasmJs
import org.jetbrains.kotlin.gradle.ExperimentalKotlinGradlePluginApi
import org.jetbrains.kotlin.gradle.plugin.KotlinPlatformType

kotlin {
    // Every target but the web: Android, iOS, macOS, and the JVM.
    @OptIn(ExperimentalKotlinGradlePluginApi::class)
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

## Platform notes

- **iOS.** Capsa comes through Kotlin Multiplatform, with no CocoaPods or Swift package of its own: Xcode links the framework of your shared module as in any Kotlin Multiplatform project. Compose Multiplatform screens run on iOS as they are, on either host. SwiftUI screens use `CapsaViewModel`, see [Hosting](Hosting#swiftui).
- **The desktop.** `capsa-compose` brings `kotlinx-coroutines-swing` at runtime, so decisions run on the Swing event thread. A desktop app with `capsa-viewmodel` and no Compose adds `kotlinx-coroutines-swing` itself: without a main dispatcher, decisions run on `Dispatchers.Default`.
- **Android release builds.** `capsa-core` ships R8 rules that keep the class names of facts and effects, so a crash report reads `LikeClicked`, not `a.b`. You add no rules of your own.
