# Capabilities and slices

A capability owns one user scenario of a screen: a like, a search, a tile of a dashboard. It holds the scenario’s state in its slice and decides what every fact means for it. This page shows every part of a capability on the dashboard of the demo app, then the rules that keep capabilities small and independent.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/dashboard-android.webp" width="280" alt="The dashboard on Android: two tiles load the weather and the open tasks, and one button refreshes both"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/dashboard-ios.webp" width="280" alt="The dashboard on iOS: the same tiles and the same refresh"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/dashboard-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>Three capabilities on one screen: the weather, the tasks, and the refresh button that tells both to load again. Click a video to watch it in full size.</sub>

## A whole capability

The weather tile loads the temperature when the screen opens and loads it again on a refresh:

```kotlin
import com.mairwunnx.capsa.Capability
import com.mairwunnx.capsa.CapabilityScope
import com.mairwunnx.capsa.Decision
import com.mairwunnx.capsa.Load
import com.mairwunnx.capsa.Signal
import com.mairwunnx.capsa.WorkKey
import com.mairwunnx.capsa.capability

data class WeatherSlice(val celsius: Load<Int> = Load.Loading)

sealed interface WeatherSignal : Signal
data class WeatherLoaded(val celsius: Int) : WeatherSignal
data object WeatherFailed : WeatherSignal

class WeatherPorts(val celsius: suspend () -> Int)

private val LOAD = WorkKey("load")

context(_: CapabilityScope)
fun weather(ports: WeatherPorts): Capability<WeatherSlice> = capability<WeatherSlice, Nothing, WeatherSignal>(name = "weather", initial = WeatherSlice()) {
    val works = object {
        fun load() = work(key = LOAD, onError = { WeatherFailed }) { WeatherLoaded(ports.celsius()) }
    }

    bootstrap { state -> Decision(state = state, work = works.load()) }
    onSignal<RefreshRequested> { _, _ -> Decision(state = WeatherSlice(), work = works.load()) }
    onSignal<WeatherLoaded> { state, loaded -> Decision(state = state.copy(celsius = Load.Loaded(loaded.celsius))) }
    onSignal<WeatherFailed> { state, _ -> Decision(state = state.copy(celsius = Load.Failed)) }
}
```

Read it from the top: the slice, the signals the capability owns, its ports, the key of its work, and then the capability itself. Inside the block come the works, the bootstrap, and one reaction per fact.

## Slices

A slice is an immutable value with defaults, so its initial value is obvious. It keeps what the data means: `celsius: Load<Int>`, not `"20 °C"`. The projection makes the text, so a test compares plain values and a change of wording never touches the logic.

- `Load<T>` with `Loading`, `Loaded(value)`, and `Failed` describes loaded data. It holds no exception, so transport details stay out of the slice.
- A field that only the UI needs, such as an expanded card, belongs in the projection or in the composable.
- A sealed slice needs its type stated in `capability<…>`. Otherwise Kotlin narrows it to the type of the initial value, such as `DownloadSlice.Idle`, and no reaction can move it on.

## Three types

`capability<WeatherSlice, Nothing, WeatherSignal>` names what the capability owns: its slice, its intents, and its signals. Always state all three, and use `Nothing` for none. The weather owns no intents, since no button belongs to it. The counter of [Getting started](Getting-started) owns no signals, and a capability without signals of its own starts no works.

The types let the compiler check who owns what:

- `onIntent` accepts only the capability’s own intents. The weather can’t react to `RefreshClicked`: its intent type is `Nothing`.
- `Decision(signal = …)` accepts only the capability’s own signals. The weather can’t send `RefreshRequested`, because that signal belongs to the refresh capability.
- A work answers with the capability’s own signals, both its result and its `onError`. A work that answers with a neighbour’s signal doesn’t compile.

So when you read a capability, its type tells you everything it can say. Every signal it sends comes from its own facts file, and every foreign signal it hears shows up as an import.

## The bootstrap

`bootstrap { state -> Decision(…) }` is the first decision of a capability. Start the initial load and the subscriptions here.

- The runtime runs it once, before any other fact. The bootstraps of a screen run in the order of installation, then the signals they send, and only then the first fact from the UI.
- It gets the initial slice, or the restored one after the process died. Works don’t survive the death of the process, so the bootstrap starts them again. Skip what the slice already holds: `work = works.load().takeIf { state.celsius == Load.Loading }`.
- It doesn’t wait for its works. They run on their own, and their answers come later as signals.
- A rotation doesn’t run it again, and neither does a return from the back stack while the host keeps the runtime: a view model always does, `rememberCapsa` only inside a `RetainedValuesStore`, see [Hosting](Hosting#the-back-stack). To refresh on return, use an intent from the UI or a stream with `whileVisible`, see [Streams](Streams).
- A capability has at most one bootstrap, and one with nothing to start has none.

## Reactions

A capability reacts to facts with two functions:

- `onIntent<F> { state, intent -> … }` reacts to the capability’s own intents.
- `onSignal<F> { state, signal -> … }` reacts to any signal: the answers of its own works, a neighbour’s signals, and signals from the host.

A reaction to a sealed interface takes all of its subtypes. Every reaction is a pure function: it does no I/O, reads no clock, and launches no coroutines. Everything the world must do leaves the reaction as a work or an effect.

### One owner per intent

Each intent has one owner on the screen. `install` throws `IllegalArgumentException` when a second capability reacts to the same intent, to its supertype, or to its subtype. A neighbour that needs to know about the click listens to the owner’s signal.

The refresh button of the dashboard belongs to neither tile. So a small capability with a `Unit` slice owns it and turns the click into a signal:

```kotlin
import com.mairwunnx.capsa.Capability
import com.mairwunnx.capsa.CapabilityScope
import com.mairwunnx.capsa.Decision
import com.mairwunnx.capsa.Intent
import com.mairwunnx.capsa.Signal
import com.mairwunnx.capsa.capability

sealed interface DashboardIntent : Intent
data object RefreshClicked : DashboardIntent

sealed interface DashboardSignal : Signal

/** Tells every tile of the dashboard to load again. */
data object RefreshRequested : DashboardSignal

context(_: CapabilityScope)
fun dashboardRefresh(): Capability<Unit> = capability<Unit, DashboardIntent, DashboardSignal>(name = "refresh", initial = Unit) {
    onIntent<RefreshClicked> { state, _ -> Decision(state = state, signal = RefreshRequested) }
}
```

Both tiles react to `RefreshRequested` with `onSignal`, and neither knows about the other. [Communication](Communication) has more ways for capabilities and screens to talk.

### Reactions that overlap

One fact class gets one reaction in a capability. Two reactions for one fact would make the result depend on the order, so Capsa refuses them:

- A reaction to a supertype and one to its subtype, such as `onSignal<WeatherSignal>` and `onSignal<WeatherLoaded>`, fail when the capability is built. On Kotlin/Native the build can’t compare classes and only catches two reactions to the same class.
- A fact that implements two unrelated interfaces with a reaction each passes the build everywhere. It fails in `decide` the moment it arrives, as a `DecideFailed` violation, and the slice stays as it was.

Give each fact one place in the hierarchy. To treat subtypes differently, react to the supertype once and sort them out with `when`.

## Decisions

A reaction returns everything it decided as one `Decision`. Nothing happens halfway through a reaction: the runtime acts on the decision after the reaction returns.

| Argument | What it holds |
|---|---|
| `state` | The new slice. Pass the old one to keep it |
| `effect`, `effects` | Commands for the host: navigation, a snackbar, analytics |
| `work`, `works` | Works to start. They answer with the capability’s own signals |
| `cancel`, `cancels` | Keys of the capability’s works to stop |
| `signal`, `signals` | The capability’s own signals for its neighbours |

Name every argument, `state =` too. The names tell a reader what the decision does without a look at the types. [`capsa-detekt`](Installation#lint-with-detekt) reports a decision with an argument by position.

A single argument takes one item, and a `null` there means “nothing”. So a condition fits right into the call. The search of the demo starts a request for a typed query and cancels the old one for a blank query:

```kotlin
onIntent<QueryChanged> { state, changed ->
    val blank = changed.text.isBlank()
    // A blank query needs no request: it clears the results and cancels the request still running.
    Decision(
        state = state.copy(query = changed.text, results = if (blank) Load.Loaded(emptyList()) else Load.Loading),
        work = works.search(changed.text).takeUnless { blank },
        cancel = SEARCH.takeIf { blank },
    )
}
```

### The order

The runtime applies a decision in a fixed order:

1. It stores the slice.
2. It hands the effects to the host.
3. It cancels the works by their keys.
4. It starts the new works.
5. It handles the signals, before the next fact from the queue.

Inside one kind, the single item goes first, then the list. A cancel goes before a start, so `cancel = LOAD` together with `work = works.load()` restarts the load. Works start in order but run concurrently, and their answers come in the order they finish. When one work needs the result of another, start it in the reaction to the other’s signal. [Work and cancellation](Work-and-cancellation) has the details.

### An early return

A reaction is a lambda, so `return@onIntent` leaves it early with a decision. Here a profile form ignores a second tap on Save while the first request runs. The demo writes the same check as the first branch of its `when`:

```kotlin
onIntent<SaveClicked> { state, _ ->
    if (state.sending) return@onIntent Decision(state = state)
    when {
        state.name.isBlank() -> Decision(state = state.copy(error = ProfileError.EmptyName))
        '@' !in state.email -> Decision(state = state.copy(error = ProfileError.BadEmail))
        else -> Decision(state = state.copy(sending = true), work = works.send(state.name, state.email))
    }
}
```

## Works in one place

A capability groups its works in a local object at the top of its block, and reactions call them by name:

```kotlin
context(_: CapabilityScope)
fun clock(): Capability<ClockSlice> = capability<ClockSlice, Nothing, ClockSignal>(name = "clock", initial = ClockSlice()) {
    val works = object {
        fun ticks() = stream(key = TICK, onError = { ClockFailed }, whileVisible = true) {
            flow {
                while (true) {
                    delay(1.seconds)
                    emit(Ticked)
                }
            }
        }
    }

    bootstrap { state -> Decision(state = state, work = works.ticks()) }
    onSignal<Ticked> { state, _ -> Decision(state = state.copy(seconds = state.seconds + 1)) }
    // A tick can’t fail, but every work names the signal of its failure.
    onSignal<ClockFailed> { state, _ -> Decision(state = state) }
}
```

Inside the `capability` block, `work` and `stream` are members of the builder, typed to the capability’s signals. So they need no type argument and no import, and `flow { emit(Ticked) }` compiles although `Ticked` and `ClockFailed` are different types. Outside the block, the top-level `work` and `stream` may need the type: `work<ClockSignal>(…)`. That’s why works belong inside the block.

The object holds functions only, never state. All state lives in the slice.

## When to send a signal

A signal is news for the neighbours. Send one when another capability must learn what this one decided: the number of likes changed, a filter moved, a form went out. Don’t send one in three cases:

- **Your own state.** Change the slice in the same decision. A signal to yourself costs an extra pass and brings the chain closer to the limit.
- **The answer of a work.** It is a signal already, and every capability that reacts to it gets it. Don’t forward it.
- **A command for the host.** Navigation, a snackbar, or analytics leave as an effect.

A chain of signals deeper than 8 is a loop, and the runtime breaks it with a `SignalCycle` violation. A signal that no capability handles is a bug too: add the neighbour’s reaction in the same change as the signal.

## How big a capability gets

Keep a capability to about 150 lines or 12 facts. Past that it holds two scenarios, so split it in two and let them talk through signals. A screen of five small capabilities reads and tests better than one big one.

Name the function after the scenario, with a noun and no suffix: `weather(ports)`, `likes(ports)`, not `weatherCapability`. Only the host and tests call it.

## Read next

[Hosting](Hosting) installs capabilities into a screen. [Testing](Testing) checks them with `replay` and the harness. The CSA wiki explains the ideas behind this page in [Five rules](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Five-rules) and [Data flow](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Data-flow).
