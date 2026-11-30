# Work and cancellation

A capability describes its requests as data, and the runtime runs them, cancels them by key, and drops the results of the runs it cancelled. You write no jobs, no request ids, and no checks against the current query. This page covers one-shot works. Subscriptions live on [Streams](Streams).

## A work

The search of the demo sends a request for every query:

```kotlin
import com.mairwunnx.capsa.Capability
import com.mairwunnx.capsa.CapabilityScope
import com.mairwunnx.capsa.Decision
import com.mairwunnx.capsa.Intent
import com.mairwunnx.capsa.Load
import com.mairwunnx.capsa.Signal
import com.mairwunnx.capsa.WorkKey
import com.mairwunnx.capsa.capability
import kotlin.time.Duration.Companion.milliseconds

data class SearchSlice(val query: String = "", val results: Load<List<String>> = Load.Loaded(emptyList()))

sealed interface SearchIntent : Intent
data class QueryChanged(val text: String) : SearchIntent

sealed interface SearchSignal : Signal
data class ResultsLoaded(val items: List<String>) : SearchSignal
data object SearchFailed : SearchSignal

class SearchPorts(val search: suspend (query: String) -> List<String>)

private val SEARCH = WorkKey("search")

context(_: CapabilityScope)
fun search(ports: SearchPorts): Capability<SearchSlice> = capability<SearchSlice, SearchIntent, SearchSignal>(name = "search", initial = SearchSlice()) {
    val works = object {
        // WorkPolicy.Latest by default: each new character cancels the pause or the request of the previous one.
        fun search(query: String) = work(key = SEARCH, onError = { SearchFailed }, debounce = 300.milliseconds) { ResultsLoaded(ports.search(query)) }
    }

    onIntent<QueryChanged> { state, changed ->
        val blank = changed.text.isBlank()
        // A blank query needs no request: it clears the results and cancels the request still running.
        Decision(
            state = state.copy(query = changed.text, results = if (blank) Load.Loaded(emptyList()) else Load.Loading),
            work = works.search(changed.text).takeUnless { blank },
            cancel = SEARCH.takeIf { blank },
        )
    }
    onSignal<ResultsLoaded> { state, loaded -> Decision(state = state.copy(results = Load.Loaded(loaded.items))) }
    onSignal<SearchFailed> { state, _ -> Decision(state = state.copy(results = Load.Failed)) }
}
```

`work(key, onError) { … }` describes one call:

- The block is a `suspend` function that returns one signal of the capability, here `ResultsLoaded`.
- `onError` turns an exception into a signal, here `SearchFailed`. A failure becomes state, not a crash.
- The runtime starts the work after the reaction returns, on the work dispatcher of the config, `Dispatchers.Default` by default. The result comes back as a signal, and a reaction handles it like any other.

<table>
  <tr>
    <th>Android</th>
    <th>iOS</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/search-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/search-android.webp" width="280" alt="The search on Android: the user types a fruit letter by letter, and the list shows only the fruits for the last query"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/search-android.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
    <td align="center"><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/search-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/search-ios.webp" width="280" alt="The search on iOS: the same typing and the same results"></a><br><br><a href="https://github.com/MairwunNx/Capsa/blob/master/docs/media/search-ios.mp4"><img src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/media/watch-en.png" height="40" alt="Watch the video"></a></td>
  </tr>
</table>

<sub>Every letter restarts the request, and a slow result for an old query never replaces the new results. Click a video to watch it in full size.</sub>

The pause before the request, `debounce`, and `retry` live on [Debounce and retries](Debounce-and-retries).

## Keys

Every work has a `WorkKey`, kept in a `private val` of the capability file. The key names the work for the policy, for a cancel, and for the journal. The runtime prefixes it with the capability’s name, so two capabilities may both use `WorkKey("load")`. A capability with two works gives them two keys: the note details of the demo watch the note under `WATCH` and save the star under `STAR`.

## Policies

A policy decides what happens when a work starts while an earlier run with the same key is still active.

| Policy | A new start | Fits |
|---|---|---|
| `WorkPolicy.Latest`, the default | Cancels the running work and starts the new one | A search, a refresh, anything where the newest request wins |
| `WorkPolicy.KeepExisting` | Does nothing while the earlier run is active | An initial load, a subscription, a submit button |
| `WorkPolicy.Parallel` | Runs next to the earlier one | Independent requests under one key, such as the uploads of several photos |

The profile form sends with `KeepExisting`, so a second tap on Save sends nothing while the first request runs:

```kotlin
fun send(name: String, email: String) = work(key = SEND, onError = { ProfileFailed }, policy = WorkPolicy.KeepExisting) {
    ports.send(name, email)
    ProfileSent
}
```

`KeepExisting` ignores a new start even with other parameters: a reload with a new filter would show the result for the old one. So anything that depends on input takes `Latest`. `KeepExisting` also ignores a start while an earlier run waits for the screen to come back, see [Streams](Streams#paused-while-hidden).

## Cancellation

A decision cancels works by key. A blank query in the search cancels the running request:

```kotlin
Decision(state = state.copy(query = "", results = Load.Loaded(emptyList())), cancel = SEARCH)
```

- `cancel` takes one key, `cancels` a list. A key with nothing running is fine.
- A cancel stops every run of the key, the runs of `Parallel` too.
- A cancel goes before a start in the same decision, so `cancel = LOAD` with `work = works.load()` restarts the load. Under `Latest` the start alone does the same.
- The end of the host cancels every work: the view model is cleared, or Compose retires the runtime of `rememberCapsa`, see [Hosting](Hosting).

### Stale results

A cancelled request may still return a result: its signal may already wait in the queue, or arrive just after the cancel. The runtime remembers the runs it cancelled and drops their signals before any reaction sees them. A late result for “ca” never replaces the results for “cat”.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/stale-signal-dark.svg">
  <img alt="WorkPolicy.Latest: the query “cat” cancels the work for “ca”. The cancelled request still answers late, and the runtime drops that answer, so the slice keeps the results for “cat”" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/stale-signal-light.svg">
</picture>

The journal shows a dropped signal as `search: drop signal ResultsLoaded(…) from cancelled work "search"`, and a test sees it as `WorkEvent.Dropped`, see [Testing](Testing).

### A cancel doesn’t undo the request

A cancel stops the work’s coroutine, not the server. The server may have already processed the request: the like may be saved, the form may be sent. Capsa only drops the signal with the result.

So send requests that survive a cancel. The like of the demo sends the state it wants, `setLiked(true)`, not a toggle, so the server ends with the last state. A request that must never run twice, such as a payment, needs an idempotency key that the server checks.

## The order of works

A decision starts its works in order, `work` first and then the list `works`. They run concurrently, and their signals come in the order they finish, so don’t rely on it.

### One after another

When a work needs another’s result, start it in the reaction to its signal. This weather tile finds the city and then loads its temperature:

```kotlin
sealed interface ForecastSignal : Signal
data class CityFound(val city: String) : ForecastSignal
data class ForecastLoaded(val celsius: Int) : ForecastSignal
data object ForecastFailed : ForecastSignal

class ForecastPorts(val city: suspend () -> String, val celsius: suspend (city: String) -> Int)

private val CITY = WorkKey("city")
private val FORECAST = WorkKey("forecast")

context(_: CapabilityScope)
fun forecast(ports: ForecastPorts): Capability<WeatherSlice> = capability<WeatherSlice, Nothing, ForecastSignal>(name = "forecast", initial = WeatherSlice()) {
    val works = object {
        fun city() = work(key = CITY, onError = { ForecastFailed }) { CityFound(ports.city()) }
        fun forecast(city: String) = work(key = FORECAST, onError = { ForecastFailed }) { ForecastLoaded(ports.celsius(city)) }
    }

    bootstrap { state -> Decision(state = state, work = works.city()) }
    onSignal<CityFound> { state, found -> Decision(state = state, work = works.forecast(found.city)) }
    onSignal<ForecastLoaded> { state, loaded -> Decision(state = state.copy(celsius = Load.Loaded(loaded.celsius))) }
    onSignal<ForecastFailed> { state, _ -> Decision(state = state.copy(celsius = Load.Failed)) }
}
```

Each step is a fact in the journal, and a test checks the slice between the steps.

### Together, with one signal

When the screen needs two results at once, ask for both inside one work with `async`:

```kotlin
val works = object {
    fun load() = work(key = LOAD, onError = { OverviewFailed }) {
        coroutineScope {
            val celsius = async { ports.celsius() }
            val openTasks = async { ports.openTasks() }
            OverviewLoaded(celsius = celsius.await(), openTasks = openTasks.await())
        }
    }
}
```

The two requests run side by side and end in one signal. When one fails, `coroutineScope` cancels the other, and `onError` gets one error. Two separate works would leave the slice half loaded in between. When two parts of the screen load and fail on their own, as the tiles of the dashboard do, keep them in two capabilities instead.

## Read next

[Streams](Streams) keeps a subscription running and pauses it while nobody sees the screen. [Debounce and retries](Debounce-and-retries) waits before a request and repeats a failed one. [Testing](Testing) checks works on virtual time. The CSA wiki explains why works are data in [Work as data](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Work-as-data).
