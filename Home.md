# 📦 Capsa

Capsa is the Kotlin Multiplatform engine for [Capability Slice Architecture](https://github.com/MairwunNx/Capability-Slice-Architecture): screens of small capabilities, each with its own slice of state. It runs on Android, iOS, macOS, and the JVM.

A whole counter screen:

```kotlin
context(_: CapabilityScope)
fun counter(): Capability<CounterSlice> = capability<CounterSlice, CounterIntent, Nothing>(name = "counter", initial = CounterSlice()) {
    onIntent<PlusClicked> { state, _ -> Decision(state = state.copy(count = state.count + 1)) }
    onIntent<MinusClicked> { state, _ -> Decision(state = state.copy(count = state.count - 1)) }
    onIntent<ResetClicked> { _, _ -> Decision(state = CounterSlice()) }
}

@Composable
fun CounterScreen() {
    val screen = rememberCapsa { expose(install(counter())) }
    val state by screen.state.collectAsStateWithLifecycle()
    CounterContent(state, onIntent = screen::send)
}
```

[Getting started](Getting-started) builds it step by step, with its test.

## Start here

| Page | What you get |
|---|---|
| [Installation](Installation) | Capsa in your Gradle build |
| [Getting started](Getting-started) | The counter and its test, in about 15 minutes |
| [Concepts](Concepts) | Every entity of Capsa in one table |
| [Capabilities and slices](Capabilities-and-slices) | Every part of a capability |
| [Hosting](Hosting) | Where the runtime lives: `CapsaViewModel` or `rememberCapsa` |

Then the async part: [Work and cancellation](Work-and-cancellation), [Streams](Streams), [Debounce and retries](Debounce-and-retries). After it, [Effects](Effects), [Projections](Projections), [Saving state](Saving-state), [Testing](Testing), [Observability](Observability), and [Performance](Performance). [Requirements](Requirements) lists the minimum versions of every platform.

## How a fact flows

The UI sends an intent, and a capability decides what it means for its slice. The runtime starts the works of the decision and hands its effects to the host, and a projection turns the new slice into a UI model.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/flow-dark.svg">
  <img alt="How a fact flows through a Capsa screen: the UI sends an intent, the runtime calls decide on a capability, the decision starts a work, the work returns a signal, the projection turns the new slice into a UI model, and the host performs the effects" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/flow-light.svg">
</picture>

## More

- **Moving a screen to Capsa:** [Migrating a screen](Migrating-a-screen) takes it from MVVM step by step, while the old screen keeps working.
- **A question:** the [FAQ](FAQ) answers the first ones, such as why not MVI and whether a small screen needs Capsa.
- **A coding agent:** [AI agents](AI-agents) installs the `capsa` skill, which sets Capsa up, moves a screen, writes a new one, or reviews code.
- **The demo app:** every example here is a screen of [`kotlin/samples`](https://github.com/MairwunNx/Capsa/tree/master/kotlin/samples), on Android, iOS, and the desktop.
- **The rules behind it:** Capsa implements [Capability Slice Architecture](https://github.com/MairwunNx/Capability-Slice-Architecture) (CSA). The [CSA wiki](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki) explains why the rules are what they are.
- **Working on Capsa:** [Releasing](Releasing) shows how a version gets out and what the weekly autopilot does.
