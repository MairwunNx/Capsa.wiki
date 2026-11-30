# FAQ

Short answers to the questions people ask first. Each one links to the page that goes deeper.

## Why not MVI?

Capsa keeps what MVI does well: an intent comes in, a pure function returns the new state, and side effects leave as data. It cuts the one big reducer into small capabilities. Each owns its slice and its facts, so a like and a search on one screen never touch each other’s state, and you test each one alone.

Capsa also makes async work part of the decision. A reaction returns the request it wants, and the runtime starts it, cancels it by its key, and drops the answer that comes too late. In MVI that lives in middleware or in the view model, and each screen writes it again. The CSA wiki compares the two in [Comparison](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Comparison#mvi).

## My screen is small. Do I need all of this?

No. A screen needs intents, a slice, one capability, and a host. The [counter](Getting-started) is three intents, a data class, and three reactions, and `rememberCapsa` hosts it in one line. Works, effects, projections, and saved state come when the screen asks for them. [Concepts](Concepts#you-dont-need-all-of-it) lists what each one adds.

A screen with one scenario reads fine in plain MVVM too. Capsa pays off when a screen carries several independent scenarios, async work that races, or logic you want to test without a device. The CSA wiki weighs it in [Tradeoffs](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Tradeoffs).

## Can I use Capsa without Compose?

Yes. `capsa-core` knows nothing of the UI, and `CapsaViewModel` from `capsa-viewmodel` works with any UI that can collect a `StateFlow`: Android views, SwiftUI, or a desktop toolkit. Collect the state and `effects.flow` only while the screen is shown, for example with `repeatOnLifecycle(STARTED)` in a fragment: the runtime counts a collected screen as visible. `capsa-compose` adds `rememberCapsa`, `CollectEffects`, and `Slot` for Compose. [Hosting](Hosting) covers both.

## How does it work with Hilt or Koin?

As any view model does. `CapsaViewModel` is an AndroidX `ViewModel`, so Hilt creates it with an `@Inject` constructor and Koin with its `viewModel { }` definition. The container passes the services to the view model, and the view model builds the ports and installs the capabilities. Capabilities never enter the graph: only a host may create them. [Ports and wiring](Ports-and-wiring#any-di-container) shows it.

## What about iOS and SwiftUI?

Compose Multiplatform screens run on iOS as they are, the demo app included. A SwiftUI screen takes `CapsaViewModel` from your shared Kotlin module, sends intents to it, and collects the UI model and the effects while the view is on screen. The capabilities and their tests stay in Kotlin, shared with Android. [Hosting](Hosting#swiftui) lists what the Swift side does.

## Is there Capsa for F#, Swift, or another language?

Capsa runs on Kotlin Multiplatform only: Android, iOS, macOS, and the JVM. Capability Slice Architecture itself doesn’t depend on a platform: it names the rules and the guarantees that any implementation owes. The CSA wiki lists the implementations and the contract they follow in [Implementations](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Implementations).

## Does it run in the browser?

Not yet: Capsa has no `js` and no `wasmJs` targets. A module that also builds for the web keeps Capsa in a source set of its own, as [Installation](Installation#a-module-that-also-builds-for-the-web) shows. [Requirements](Requirements) lists every target and minimum version.

## Is it ready for production?

Capsa is a preview until `1.0.0`: every `0.x` release may still change the API. Its tests on every target, the benchmarks of each release, and the crash-free release build guard the behaviour. Try it on one screen, and tell me what gets in your way in the [issues](https://github.com/MairwunNx/Capsa/issues).

## Will a bug in a capability crash my app?

In a debug build, yes, at once, so you see it while you write it. In a release build, no: Capsa logs the error with the last events of the screen and keeps the last good state. The JVM has no debug flag to read, so there Capsa stays crash-free until you set `Capsa.failFast`. [Errors and crash-free release](Errors-and-crash-free-release) shows both.

## Can my coding agent write Capsa screens?

Yes. The `capsa` skill teaches an agent the rules, and its commands set Capsa up, move a screen, write a new one, and review code. [AI agents](AI-agents) installs them.
