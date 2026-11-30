# FAQ

Short answers, each with a link to the page that goes deeper.

## Why not MVI?

Capsa keeps what MVI does well: an intent comes in, and a pure function returns the new state and the side effects as data. It cuts the one big reducer into small capabilities, so a like and a search on one screen never touch each other’s state, and you test each one alone.

Async work is part of the decision too: a reaction returns the request it wants, and the runtime starts it, cancels it by its key, and drops the result of a cancelled run. In MVI each screen writes that again in middleware or the view model. The CSA wiki compares the two in [Comparison](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Comparison#mvi).

## My screen is small. Do I need all of this?

No. The [counter](Getting-started) is three intents, a data class, and three reactions, and `rememberCapsa` hosts it in one line. The rest comes when the screen asks for it: [Concepts](Concepts#you-dont-need-all-of-it) lists what each part adds.

A screen with one scenario reads fine in plain MVVM too. Capsa pays off with several independent scenarios, concurrent requests whose results can arrive out of order, or logic you want to test without a device. The CSA wiki weighs it in [Tradeoffs](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Tradeoffs).

## Can I use Capsa without Compose?

Yes. `capsa-core` knows nothing of the UI, and `CapsaViewModel` from `capsa-viewmodel` works with any UI that can collect a `StateFlow`: Android views, SwiftUI, or a desktop toolkit. Collect the state and `effects.flow` only while the screen is shown, for example with `repeatOnLifecycle(STARTED)` in a fragment: while something collects them and the app is in the foreground, the runtime counts the screen as visible. `capsa-compose` adds `rememberCapsa`, `CollectEffects`, and `Slot` for Compose. [Hosting](Hosting) covers both.

## How does it work with Hilt or Koin?

As any view model does. `CapsaViewModel` is an AndroidX `ViewModel`, so Hilt creates it with an `@Inject` constructor and Koin with its `viewModel { }` definition. The container passes the services to the view model, and the view model builds the ports and installs the capabilities. Capabilities never enter the graph: only a host or a test may create them. [Ports and wiring](Ports-and-wiring#any-di-container) shows it.

## What about iOS and SwiftUI?

Compose Multiplatform screens run on iOS as they are, the demo app included. A SwiftUI screen takes `CapsaViewModel` from your shared Kotlin module, sends intents to it, and collects the UI model and the effects while the view is on screen. The capabilities and their tests stay in Kotlin, shared with Android. [Hosting](Hosting#swiftui) lists what the Swift side does.

## Is there Capsa for F#, Swift, or another language?

Not yet: Capsa runs on Kotlin Multiplatform only. Capability Slice Architecture itself names rules and guarantees for any platform, and the CSA wiki lists the implementations in [Implementations](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Implementations).

## Does it run in the browser?

Not yet: Capsa has no `js` and no `wasmJs` targets. A module that also builds for the web keeps Capsa in a source set of its own, as [Installation](Installation#a-module-that-also-builds-for-the-web) shows. [Requirements](Requirements) lists every target and minimum version.

## Is it ready for production?

Tests on every target check its behaviour, and a release stops when its benchmarks get more than 25 % slower than the baseline. Until `1.0.0`, a `0.x` release may still change the API. Try it on one screen, and tell me what gets in your way in the [issues](https://github.com/MairwunNx/Capsa/issues).

## Will a bug in a capability crash my app?

In a debug build, yes, at once, so you see it while you write it. In a release build, no: Capsa logs the error with the last events of the screen and keeps the last valid state. The JVM has no debug flag to read, so there Capsa stays crash-free until you set `Capsa.failFast`. [Errors and crash-free release](Errors-and-crash-free-release) shows both.

## Can my coding agent write Capsa screens?

Yes. The `capsa` skill teaches an agent the rules, and its commands set Capsa up, move a screen, write a new one, and review code. [AI agents](AI-agents) installs them.
