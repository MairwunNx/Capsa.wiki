# Testing

A capability is a pure function from a slice and a fact to a decision, so you test it without a device, an emulator, or a mock library. `capsa-test` gives you two tools: `replay` feeds facts straight into a capability, and `capsaHarness` runs the real runtime on virtual time. Both run in plain `commonTest`, on every target.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/testing-dark.svg">
  <img alt="Two ways to test. capsaHarness runs a real runtime on virtual time in a runTest: append queues a fact, runCurrent runs what is due now, advanceTimeBy moves the virtual clock, and the test reads stateOf, takeEffects, workEvents, and violations. replay feeds facts straight into decide of one capability, starts no works, and returns the states, works, effects, and signals that decide returned" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/testing-light.svg">
</picture>

## Add it to the build

`capsa-test` goes into the test source set, next to the module with your capabilities:

```kotlin
kotlin {
    sourceSets {
        commonTest.dependencies {
            implementation(libs.capsa.test)
        }
    }
}
```

[Installation](Installation) shows the version catalog entry. `capsa-test` brings `kotlinx-coroutines-test` with it, so `runTest` is already there.

## What to test where

| What | How |
|---|---|
| A reaction | `replay`: facts go straight into the capability. Check the slice, the effects, and which works and signals it asked for |
| A bootstrap | `replay(Started, …)`, from the initial and from a restored slice |
| Works, debounce, retries, timers | `capsaHarness` with fake ports. Move the clock, then check the slice, the effects, and the work events |
| A chain of signals between capabilities | `capsaHarness` with every capability of the chain |
| A projection | A plain function test |
| A host | Only when the host does something itself, such as saving or handling an effect |

Don’t test what the runtime guarantees: the order of facts, the dropped answer of a cancelled work, one delivery of each effect. Capsa’s own tests check it. The CSA wiki explains the levels in [Testing](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Testing).

## Replay a capability

Every test creates its capability in `inCapabilityScope`: only a host and a test may call a constructor with `context(_: CapabilityScope)`. A port is a lambda, so the fake one is a lambda too. Here is the like of the demo:

```kotlin
import com.mairwunnx.capsa.test.inCapabilityScope
import com.mairwunnx.capsa.test.replay
import kotlin.test.Test
import kotlin.test.assertEquals

class LikeTest {

    private val likes = inCapabilityScope { likes(LikePorts { liked -> if (liked) 129 else 128 }, likes = 128) }

    @Test
    fun `a click shows the like at once`() {
        val replay = likes.replay(LikeClicked)

        assertEquals(LikeSlice(liked = true, likes = 129), replay.state)
        assertEquals(1, replay.works.size)
    }

    @Test
    fun `a failed save rolls the like back`() {
        val replay = likes.replay(LikeClicked, LikeFailed)

        assertEquals(listOf(LikeSlice(liked = true, likes = 129), LikeSlice(liked = false, likes = 128)), replay.states)
        assertEquals(listOf(ShowLikeError), replay.effects)
    }
}
```

`replay` calls the reactions one by one and keeps every decision. It starts no works and handles no signals: the second test feeds `LikeFailed` by hand, as if the save had failed. That’s why a replay needs no coroutines and runs as fast as a plain function call.

| Member | What it holds |
|---|---|
| `state`, `states` | The slice after the last fact, and after each one |
| `effects`, `works`, `signals` | What the decisions asked for, in order. Nothing of it ran |
| `steps` | Each accepted fact with its `Decision` |
| `ignored` | The facts the capability doesn’t handle |
| `from = …` | The slice before the first fact, `initial` by default |

### The bootstrap

`Started` runs the bootstrap, as the runtime does when the screen starts. A capability without a bootstrap ignores it. Replay it from a restored slice too, as after the death of the process:

```kotlin
import com.mairwunnx.capsa.Started

class ClockTest {

    private val clock = inCapabilityScope { clock() }

    @Test
    fun `the bootstrap starts the ticks`() {
        val replay = clock.replay(Started)

        assertEquals(1, replay.works.size)
    }

    @Test
    fun `a restored clock goes on from its seconds`() {
        val replay = clock.replay(Started, from = ClockSlice(seconds = 42))

        assertEquals(ClockSlice(seconds = 42), replay.state)
        assertEquals(1, replay.works.size)
    }
}
```

## Run the real runtime

`capsaHarness` starts the same runtime as a host, with your capabilities, inside `runTest`. Works, debounce, and retries run for real, on the virtual clock of the test. Here is the search of the demo:

```kotlin
import com.mairwunnx.capsa.Load
import com.mairwunnx.capsa.test.capsaHarness
import com.mairwunnx.capsa.test.inCapabilityScope
import kotlinx.coroutines.test.runTest
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.time.Duration.Companion.milliseconds

class SearchTest {

    @Test
    fun `fast typing sends one request after the pause`() = runTest {
        val queries = mutableListOf<String>()
        val search = inCapabilityScope { search(SearchPorts { query -> queries += query; listOf("Apple") }) }
        val harness = capsaHarness(search)

        harness.append(QueryChanged("a"))
        harness.append(QueryChanged("ap"))
        harness.append(QueryChanged("app"))
        harness.advanceTimeBy(300.milliseconds)

        assertEquals(listOf("app"), queries)
        assertEquals(SearchSlice(query = "app", results = Load.Loaded(listOf("Apple"))), harness.stateOf(search))
    }
}
```

- `append` only queues a fact. Nothing happens until the clock moves.
- `runCurrent()` runs what is due at the current moment: the facts in the queue and the works that need no time.
- `advanceTimeBy(duration)` moves the clock and runs what became due on the way. The three letters come within the debounce, so the port sees one query.
- `stateOf(capability)` reads the slice at this moment.

The harness sends `Started` when it starts, so the bootstraps run on the first `runCurrent()` or `advanceTimeBy`.

### Work events

`harness.workEvents` lists what happened to the works, in order: `WorkEvent.Started`, `Cancelled`, `Failed` (the work threw, and `onError` turned the error into a signal), and `Dropped` (a cancelled work answered anyway, and the runtime threw the answer away). A test checks with them that a stale answer never reached the slice:

```kotlin
import com.mairwunnx.capsa.WorkKey
import com.mairwunnx.capsa.test.WorkEvent
import kotlinx.coroutines.delay
import kotlin.test.assertTrue
import kotlin.time.Duration.Companion.seconds

@Test
fun `a late answer never overwrites a newer one`() = runTest {
    // The old query answers in a second, the new one in 100 ms.
    val search = inCapabilityScope {
        search(SearchPorts { query -> delay(if (query == "ap") 1000 else 100); listOf("results for $query") })
    }
    val harness = capsaHarness(search)

    harness.append(QueryChanged("ap"))
    harness.advanceTimeBy(400.milliseconds)
    harness.append(QueryChanged("app"))
    harness.advanceTimeBy(2.seconds)

    assertEquals(Load.Loaded(listOf("results for app")), harness.stateOf(search).results)
    assertTrue(WorkEvent.Cancelled("search", WorkKey("search")) in harness.workEvents)
}
```

The `delay` inside the fake port runs on the virtual clock too, so the test takes no real second.

### Effects

`harness.effects` holds every effect the runtime delivered so far, and `takeEffects()` returns them and clears the list. Check an effect where it leaves the capability, not in its handler. The like of the demo retries a failed save three times, then rolls back and shows an error:

```kotlin
import com.mairwunnx.capsa.samples.backend.NetworkException
import kotlin.time.Duration.Companion.seconds

@Test
fun `a failing save retries with backoff and then rolls back`() = runTest {
    var calls = 0
    val likes = inCapabilityScope {
        likes(LikePorts { calls++; throw NetworkException() }, likes = 128)
    }
    val harness = capsaHarness(likes)

    harness.append(LikeClicked)
    harness.runCurrent()
    assertEquals(LikeSlice(liked = true, likes = 129), harness.stateOf(likes))

    harness.advanceTimeBy(500.milliseconds)
    harness.advanceTimeBy(1.seconds)
    harness.advanceTimeBy(2.seconds)

    assertEquals(4, calls)
    assertEquals(LikeSlice(liked = false, likes = 128), harness.stateOf(likes))
    assertEquals(listOf(ShowLikeError), harness.takeEffects())
}
```

### Several capabilities

Install every capability of a chain together, and the harness runs the signals between them. On the dashboard of the demo, `dashboardRefresh` owns the refresh button and sends its own signal, while the weather and the tasks reload on it:

```kotlin
@Test
fun `one refresh reloads both tiles`() = runTest {
    var celsius = 20
    var open = 3
    val weather = inCapabilityScope { weather(WeatherPorts { celsius }) }
    val tasks = inCapabilityScope { tasks(TasksPorts { open }) }
    val harness = capsaHarness(weather, tasks, inCapabilityScope { dashboardRefresh() })
    harness.runCurrent() // the bootstraps load both tiles

    celsius = 25
    open = 1
    harness.append(RefreshClicked)
    harness.runCurrent()

    assertEquals(Load.Loaded(25), harness.stateOf(weather).celsius)
    assertEquals(Load.Loaded(1), harness.stateOf(tasks).open)
}
```

A neighbour learns of a click only through the owner’s signal, in a test as on the screen. [Communication](Communication) explains why.

### Visibility

The screen of the harness is visible from the start. Nobody collects the slices in a test, so the harness uses `CapsaVisibility.Host` and decides visibility itself. `setVisible(false)` hides the screen, and `setVisible(true)` shows it again. The clock of the demo ticks with `whileVisible = true`:

```kotlin
@Test
fun `the clock ticks only while the screen is visible`() = runTest {
    val clock = inCapabilityScope { clock() }
    val harness = capsaHarness(clock)

    harness.advanceTimeBy(3.seconds)
    assertEquals(ClockSlice(seconds = 3), harness.stateOf(clock))

    harness.setVisible(false)
    harness.advanceTimeBy(10.seconds)
    assertEquals(ClockSlice(seconds = 3), harness.stateOf(clock))

    harness.setVisible(true)
    harness.advanceTimeBy(2.seconds)
    assertEquals(ClockSlice(seconds = 5), harness.stateOf(clock))
}
```

Like `append`, `setVisible` takes effect when the clock moves. [Streams](Streams) explains what the runtime does with a hidden screen.

A port that reads the time takes the clock of the test, so the time moves with `advanceTimeBy`: `nowMillis = { testScheduler.currentTime }`.

## Strict by default

The harness is strict: the first violation of the contract fails the test at once. A fact nobody handles, a reaction that throws, or a loop of signals can’t slip through. A test that checks a violation on purpose turns strict mode off and reads the list:

```kotlin
import com.mairwunnx.capsa.CapsaViolation

@Test
fun `a fact nobody handles is a violation`() = runTest {
    val counter = inCapabilityScope { counter() }
    val harness = capsaHarness(counter, strict = false)

    harness.append(LikeClicked)
    harness.runCurrent()

    assertEquals(listOf(CapsaViolation.UnhandledFact(LikeClicked)), harness.violations)
}
```

`assertNoViolations()` fails a non-strict test that collected any. [Errors and crash-free release](Errors-and-crash-free-release) lists the violations and what a release build does with them.

## The trap: `advanceUntilIdle`

`runTest` offers `advanceUntilIdle()`, and it reads like “run everything to the end”. With Capsa it runs nothing. The harness starts the runtime in `backgroundScope`, so `runTest` doesn’t wait for it at the end, and `advanceUntilIdle()` stops as soon as only background tasks remain. This test passes, and it shows the problem:

```kotlin
import kotlinx.coroutines.test.advanceUntilIdle

@Test
fun `advanceUntilIdle waits for nothing`() = runTest {
    val search = inCapabilityScope { search(SearchPorts { delay(1.seconds); listOf("Apple") }) }
    val harness = capsaHarness(search)

    harness.append(QueryChanged("app"))
    advanceUntilIdle()

    // The runtime never even took the fact.
    assertEquals(SearchSlice(), harness.stateOf(search))
}
```

A test that expects `Load.Loaded` here fails, and one that checks only an effect list or a counter of calls may pass with nothing done. Move the clock by a duration instead:

```kotlin
harness.append(QueryChanged("app"))
harness.advanceTimeBy(1500.milliseconds) // the debounce of 300 ms, the request of a second, and a margin

assertEquals(Load.Loaded(listOf("Apple")), harness.stateOf(search).results)
```

That’s why the harness has no `advanceUntilIdle` of its own: use `runCurrent()` for what is due now and `advanceTimeBy` for timers, debounce, retries, and streams. [`capsa-detekt`](Installation#lint-with-detekt) reports `advanceUntilIdle()` in a file that uses `capsaHarness`.

## Test a host

Most screens need no host test: the capabilities and the projections carry the logic, and the host only wires them. Test the host when it does something itself, such as saving a slice or handling an effect.

`capsa-viewmodel-test` runs a `CapsaViewModel` on the virtual time of the test. Add it next to `capsa-test`, as [Installation](Installation#pick-the-modules) shows:

```kotlin
import com.mairwunnx.capsa.viewmodel.test.capsaViewModel
import com.mairwunnx.capsa.viewmodel.test.collectAsScreen
import kotlinx.coroutines.test.advanceTimeBy
import kotlinx.coroutines.test.runCurrent

class ClockViewModelTest {

    @Test
    fun `the clock ticks while the screen collects the time`() = runTest {
        val viewModel = capsaViewModel { ClockViewModel() }

        collectAsScreen(viewModel.time)
        advanceTimeBy(3.seconds)
        runCurrent()

        assertEquals("00:03", viewModel.time.value)
    }
}
```

- `capsaViewModel { … }` replaces `Dispatchers.Main`, where the view model makes decisions, and its work dispatcher with the clock of the test. It keeps the app in the foreground on every platform and creates the view model. When the test ends, it clears the view model and brings everything back, so the test needs no `@AfterTest`.
- `collectAsScreen(flow)` collects the time as a shown screen does. Without a collector the runtime counts the screen as hidden, and streams with `whileVisible` never start: the time stays `00:00`. Cancel the returned job to hide the screen: streams with `whileVisible` stop after the grace of the view model, one second by default.

A view model with a config of its own builds it on `defaultConfig()`, as [Streams](Streams) shows, or the work dispatcher of the test won’t reach it.

`rememberCapsa` keeps the runtime in the composition, and a test reaches the same code through `CapsaScope(scope, logger, config)`. Decisions run on the dispatcher of `scope`, and works take `config = CapsaScope.defaultConfig().copy(workContext = dispatcher)`.

## Run the tests

`./gradlew jvmTest` is the fastest run. `./gradlew allTests` runs every target, iOS and macOS included. Kotlin/Native doesn’t accept commas and some other symbols in test names in backticks, so keep the names of tests in `commonTest` to words and spaces.

## Read next

[Observability](Observability) shows the journal, the same events as `workEvents`, in a running app. [Migrating a screen](Migrating-a-screen) uses these tests to keep the behaviour of an old screen. The test of the counter on [Getting started](Getting-started) is the shortest example.
