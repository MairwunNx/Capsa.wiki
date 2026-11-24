# 📦 Capsa

Capsa is a Kotlin Multiplatform engine for screens built from small capabilities. Each capability owns one slice of the screen’s state and declares its async work as data: the runtime starts that work, cancels it, and drops stale results.

Capsa implements [Capability Slice Architecture](https://github.com/MairwunNx/Capability-Slice-Architecture) (CSA) on Android, iOS, macOS, and the JVM. This wiki shows how to build a screen with Capsa. The [CSA wiki](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki) explains why the rules are what they are.

## One picture

The UI sends an intent, a capability decides what it means for its slice, and the runtime carries out the rest: it starts the work, turns the new slice into a UI model, and hands the effects to the host.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/flow-dark.svg">
  <img alt="How a fact flows through a Capsa screen: the UI sends an intent, the runtime calls decide on a capability, the decision starts a work, the work answers with a signal, the projection turns the new slice into a UI model, and the host performs the effects" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/flow-light.svg">
</picture>

## Where to go

### You’re new to Capsa

Read these pages in order. After the third one you have a working screen with a test.

| Page | What you get |
|---|---|
| [Installation](Installation) | Capsa in your Gradle build, with the version catalog and the BOM |
| [Requirements](Requirements) | The minimum Kotlin, Android, JVM, iOS, and macOS, and where each one comes from |
| [Getting started](Getting-started) | A counter screen and its test, in about 15 minutes |
| [Concepts](Concepts) | Every entity of Capsa in one table |
| [Capabilities and slices](Capabilities-and-slices) | How to write a capability: its types, its bootstrap, its reactions, and its decisions |
| [Hosting](Hosting) | Where the runtime lives: `CapsaViewModel` or `rememberCapsa`, and how to choose |

Then the async part: [Work and cancellation](Work-and-cancellation), [Streams](Streams), [Debounce and retries](Debounce-and-retries). After it, [Effects](Effects), [Projections](Projections), [Saving state](Saving-state), [Testing](Testing), [Observability](Observability), and [Performance](Performance).

### You’re moving a screen to Capsa

[Migrating a screen](Migrating-a-screen) takes a screen from MVVM to capabilities step by step, while the old screen keeps working next to the new one.

### You have a question

[FAQ](FAQ) answers the first ones: why not MVI, a small screen, a UI without Compose, DI containers, and SwiftUI.

### You work with a coding agent

[AI agents](AI-agents) installs the `capsa` skill and its commands. The agent then sets Capsa up, moves a screen, writes a new one, or reviews code against the rules of CSA.

## The demo app

Every example in this wiki is a screen of the demo app in [`kotlin/samples`](https://github.com/MairwunNx/Capsa/tree/master/kotlin/samples): a counter, a search, a like, a clock, a profile form, a dashboard, a crash-free screen, and two screens that talk. It runs on Android, iOS, and the desktop.

## Working on Capsa

[Releasing](Releasing) shows how a version gets out and what the weekly autopilot does.
