# Streams

A stream is a subscription: a flow of signals that lives as long as the capability needs it. It follows a database, a socket, or a timer, and with `whileVisible` it pauses while nobody sees the screen. A stream shares keys and policies with a one-shot work, see [Work and cancellation](Work-and-cancellation).

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/clock-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/clock-android.webp" width="280" alt="The clock on Android: the seconds run, the app goes to the background, and after the return the clock goes on from the same second"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/clock-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/clock-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/clock-ios.webp" width="280" alt="The clock on iOS: the same pause in the background and the same return"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/clock-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>The clock counts only while you look at it: in the background the runtime stops its stream. Click a video to watch it in full size.</sub>

## A stream

The clock of the demo counts the seconds you spend on its screen:

```kotlin
import com.mairwunnx.capsa.Capability
import com.mairwunnx.capsa.CapabilityScope
import com.mairwunnx.capsa.Decision
import com.mairwunnx.capsa.Signal
import com.mairwunnx.capsa.WorkKey
import com.mairwunnx.capsa.capability
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow
import kotlin.time.Duration.Companion.seconds

/** How long the user has looked at the screen. */
data class ClockSlice(val seconds: Int = 0)

sealed interface ClockSignal : Signal
data object Ticked : ClockSignal
data object ClockFailed : ClockSignal

private val TICK = WorkKey("tick")

context(_: CapabilityScope)
fun clock(): Capability<ClockSlice> = capability<ClockSlice, Nothing, ClockSignal>(name = "clock", initial = ClockSlice()) {
    val works = object {
        // whileVisible: the runtime stops the ticks while the screen is hidden and starts them again when it comes back.
        fun ticks() = stream(key = TICK, onError = { ClockFailed }, whileVisible = true) { everySecond() }
    }

    bootstrap { state -> Decision(state = state, work = works.ticks()) }
    onSignal<Ticked> { state, _ -> Decision(state = state.copy(seconds = state.seconds + 1)) }
    // A tick can’t fail, but every work names the signal of its failure.
    onSignal<ClockFailed> { state, _ -> Decision(state = state) }
}

private fun everySecond(): Flow<ClockSignal> = flow {
    while (true) {
        delay(1.seconds)
        emit(Ticked)
    }
}
```

`stream(key, onError, policy, whileVisible, retry) { … }` takes a block that returns a `Flow` of the capability’s signals. Every value of the flow reaches the reactions as a signal. The stream runs until one of these comes:

- A `cancel` by its key, or a new start under `WorkPolicy.Latest`.
- The end of the flow.
- An error. `onError` turns it into a signal, and the stream ends. With `retry` the runtime subscribes again first, see [Debounce and retries](Debounce-and-retries).
- The end of the host.

A stream usually starts in the bootstrap. A flow from the data layer fits the same way. The list of notes in the demo follows the store of notes through its port:

```kotlin
fun watch() = stream(key = WATCH, onError = { NotesFailed }, policy = WorkPolicy.KeepExisting) { ports.notes().map(::NotesChanged) }
```

The runtime calls the block when the run starts, so a port hands out the flow through a function, `() -> Flow<List<Note>>`, and every start gets a fresh one. `stream` has no `debounce`: debounce the flow inside the block when you need it.

## Paused while hidden

With `whileVisible = true` the stream runs only while the screen is visible:

- When the screen hides, the runtime cancels the flow and drops its signals that still wait in the queue. The slice keeps its last value.
- When the screen comes back, the runtime calls the block again and subscribes anew.
- A stream that starts while the screen is hidden waits for it. The bootstrap of the clock runs before the first frame, and the first tick comes after the UI starts to collect.
- A stream that ended on its own stays ended. The runtime restarts only the runs that were alive when the screen hid.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/while-visible-dark.svg">
  <img alt="stream(TICK, whileVisible = true): the timer ticks while the screen is collected in the foreground. In the background the runtime cancels the stream and the slice keeps its value. A rotation comes back within the one-second grace and changes nothing. On return the runtime calls the block again, and the timer computes the time left from its deadline" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/while-visible-light.svg">
</picture>

### Two kinds of timer

The block runs again after every pause, so what a timer shows on return depends on what it counts.

**A timer that counts ticks** adds a second to its slice on every tick, as the clock does. A hidden screen gets no ticks, so the count pauses together with the screen and goes on from the same value. That’s right for the time you looked at a screen, a round of a game, or a workout.

**A timer that counts from a fixed point** keeps the deadline or the start time in its slice and computes the rest on every tick. After a return the first tick already shows the right value, however long the screen was hidden. That’s right for an offer that ends, a code that expires, or a parking ticket:

```kotlin
data class OfferSlice(val deadlineMillis: Long? = null, val left: Load<Duration> = Load.Loading)

sealed interface OfferSignal : Signal
data class DeadlineLoaded(val deadlineMillis: Long) : OfferSignal
data class TimeLeft(val left: Duration) : OfferSignal
data object OfferFailed : OfferSignal

class OfferPorts(val deadlineMillis: suspend () -> Long, val nowMillis: () -> Long)

private val LOAD = WorkKey("load")
private val TICK = WorkKey("tick")

context(_: CapabilityScope)
fun offer(ports: OfferPorts): Capability<OfferSlice> = capability<OfferSlice, Nothing, OfferSignal>(name = "offer", initial = OfferSlice()) {
    val works = object {
        fun load() = work(key = LOAD, onError = { OfferFailed }) { DeadlineLoaded(ports.deadlineMillis()) }

        fun ticks(deadlineMillis: Long) = stream(key = TICK, onError = { OfferFailed }, whileVisible = true) {
            flow {
                while (true) {
                    // The time left comes from the deadline, so the first tick after a pause is right at once.
                    val left = (deadlineMillis - ports.nowMillis()).coerceAtLeast(0).milliseconds
                    emit(TimeLeft(left))
                    if (left == Duration.ZERO) break
                    delay(1.seconds)
                }
            }
        }
    }

    bootstrap { state -> Decision(state = state, work = works.load()) }
    onSignal<DeadlineLoaded> { state, loaded ->
        Decision(state = state.copy(deadlineMillis = loaded.deadlineMillis), work = works.ticks(loaded.deadlineMillis))
    }
    onSignal<TimeLeft> { state, tick -> Decision(state = state.copy(left = Load.Loaded(tick.left))) }
    onSignal<OfferFailed> { state, _ -> Decision(state = state.copy(left = Load.Failed)) }
}
```

A reaction reads no clock, so the stream reads it through the port `nowMillis`, and the time arrives as a fact. A test passes its own clock there.

### When not to pause

`whileVisible` stops the work for as long as the screen is hidden. Leave it off when the work must go on in the background:

- **The end of a countdown sends a request**, such as the end of a parking session. Under `whileVisible` the request leaves only when the user comes back, or never. Keep the ticks for the screen on a stream with `whileVisible` and the request on a plain work that waits for the deadline:

  ```kotlin
  fun end(deadlineMillis: Long) = work(key = END, onError = { SessionFailed }) {
      delay((deadlineMillis - ports.nowMillis()).coerceAtLeast(0).milliseconds)
      ports.endSession()
      SessionEnded
  }
  ```

- **A download or an upload** that would start over after every pause.

Every work, with or without `whileVisible`, stops together with its host. A job that must outlive the screen belongs to the app: WorkManager on Android, background tasks on iOS.

## When the screen is visible

Nobody reports visibility by hand. The runtime counts the screen as visible while both hold:

- Someone collects a slice from `install`, a projection from `mapState` or `combineState`, or `effects.flow`.
- The app is in the foreground.

The clock screen collects its projection with `collectAsStateWithLifecycle()`, and that is the whole setup:

```kotlin
class ClockViewModel : CapsaViewModel() {
    private val clock = install(clock())
    val time: StateFlow<String> = clock.mapState(capsaScope) { it.seconds.toString() }
}

@Composable
fun ClockScreen() {
    val viewModel = viewModel { ClockViewModel() }
    // collectAsStateWithLifecycle stops in the background, so the runtime sees a hidden screen and stops the ticks.
    val time by viewModel.time.collectAsStateWithLifecycle()
    Text(time)
}
```

`collectAsStateWithLifecycle()` and `CollectEffects` stop collecting below `STARTED`, so the back stack and the background hide the screen. Until the first collector the screen counts as hidden.

Each platform tells the runtime about the foreground in its own way:

| Platform | The app is in the background when |
|---|---|
| Android | `ProcessLifecycleOwner` says so |
| iOS | The app goes to the background |
| macOS | The app is hidden (⌘H), or all its windows are minimized or closed. A window under another app’s window still counts as visible |
| JVM | Capsa doesn’t watch the app. Compose Desktop drops the lifecycle of a minimized window to `CREATED`, so the collectors stop on their own |

### A rotation

When the last collector leaves, the runtime waits for a grace period before it hides the screen: 1 second by default. A rotation stops the old screen and starts the new one within that time, so the clock keeps running. A short read such as `slice.first()` counts as a collector too, and the screen then stays visible for the grace period.

`CapsaVisibility.Watched(grace = …)` in the config of a host changes the period. Take the default config of the host and change only the visibility, so the journal and the work dispatcher stay:

```kotlin
class ClockViewModel : CapsaViewModel(config = defaultConfig().copy(visibility = CapsaVisibility.Watched(grace = 2.seconds)))
```

A screen of `rememberCapsa` passes `config = CapsaScope.defaultConfig().copy(…)`. A host with a logger of its own passes the same logger to `defaultConfig(logger)`.

### `collectAsStateWithLifecycle()`, not `collectAsState()`

`collectAsState()` keeps collecting as long as the composable stays in the composition. On Android, another activity of the app may cover the screen while the app stays in the foreground: the screen then counts as visible, and its streams keep running. In a minimized desktop window it never stops at all. Collect slices, projections, and effects with `collectAsStateWithLifecycle()` and `CollectEffects`.

### A collector inside the host

A view model that collects a slice itself keeps the screen visible for good, and `whileVisible` never pauses:

```kotlin
class ClockViewModel : CapsaViewModel() {
    private val clock = install(clock())

    // A collector that never leaves: the clock never pauses.
    val alwaysOn: StateFlow<ClockSlice> = clock.stateIn(viewModelScope, SharingStarted.Eagerly, ClockSlice())

    // A projection reads the slice past the counter: only the UI that collects it makes the screen visible.
    val time: StateFlow<String> = clock.mapState(capsaScope) { it.seconds.toString() }
}
```

Inside the host, read `.value` or build projections with `mapState` and `combineState`. `launch { slice.collect { } }` has the same trap as `stateIn` with `SharingStarted.Eagerly`. `SharingStarted.WhileSubscribed` passes the collectors of the UI through, so it is safe. [`capsa-detekt`](Installation#lint-with-detekt) reports an eager `stateIn` or `shareIn` inside a host.

A test of a `CapsaViewModel` without UI has the opposite problem: nobody collects, so streams with `whileVisible` never start. [Testing](Testing) shows how to collect there.

### A host that decides itself

`CapsaVisibility.Watched`, the default, counts the collectors. A host of your own that knows the visibility better passes `CapsaVisibility.Host` and calls `onVisibilityChanged`. The screen then starts visible, and only the host hides it:

```kotlin
class ClockHost(scope: CoroutineScope) : CapabilityScope {
    private val builder = CapsaBuilder()
    val clock: StateFlow<ClockSlice> = builder.install(clock())
    private val runtime = builder.build(scope, CapsaConfig(visibility = CapsaVisibility.Host))

    fun onShown() = runtime.onVisibilityChanged(true)

    fun onHidden() = runtime.onVisibilityChanged(false)
}
```

Under `Watched`, `onVisibilityChanged(false)` works as a veto: it hides the screen even while someone collects, and `true` hands the decision back to the collectors. The test harness runs on `Host` and calls it `setVisible`.

## Read next

[Debounce and retries](Debounce-and-retries) repeats a failed subscription. [Hosting](Hosting) shows where the runtime lives and how long. [Testing](Testing) checks a stream with `setVisible` and virtual time.
