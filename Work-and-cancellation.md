# Work and cancellation

A work is a request or a subscription that a capability describes as data. A reaction returns it in a `Decision`, and the runtime runs it, cancels it by its key, and drops the answers that come too late. This page covers one-shot works: keys, policies, cancellation, and the order of answers. Subscriptions live on [Streams](Streams).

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

<sub>Every letter restarts the request, and a slow answer for an old query never replaces the results of the new one. Click a video to watch it in full size.</sub>

## A work

The search of the demo sends a request for every query and shows the results:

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

`work(key, onError, …) { … }` describes one call:

- The block is a `suspend` function. It may make several calls, and it returns one signal of the capability, here `ResultsLoaded`.
- `onError` turns an exception of the block into a signal too, here `SearchFailed`. So the slice always learns how the request ended, and a failure becomes state, not a crash.
- The reaction only describes the work. The runtime starts it after the reaction returns, on the work dispatcher of the host: `Dispatchers.Default`. The answer comes back into the queue of facts, and a reaction handles it like any other signal.

The pause before the request, `debounce`, has a page of its own: [Debounce and retries](Debounce-and-retries).

## Keys

Every work has a `WorkKey`. Keep it in a `private val` of the capability file:

```kotlin
private val SEARCH = WorkKey("search")
```

The key names the work for the policy, for a cancel, and for the journal. The runtime adds the name of the capability to it, so the weather and the tasks of the dashboard both use `WorkKey("load")` without a clash. A capability with two works gives them two keys: the note details of the demo watch the note under `WATCH` and save the star under `STAR`.

## Policies

A policy decides what happens when a work starts while an earlier run with the same key is still active.

| Policy | A new start | Fits |
|---|---|---|
| `WorkPolicy.Latest`, the default | Cancels the running work and starts the new one | A search, a refresh, anything where the newest request wins |
| `WorkPolicy.KeepExisting` | Does nothing while the earlier run is active | An initial load, a subscription, a submit button |
| `WorkPolicy.Parallel` | Runs next to the earlier one | Independent requests under one key, such as the uploads of several photos |

The profile form sends itself with `KeepExisting`, so a second tap on Save sends nothing while the first request runs:

```kotlin
fun send(name: String, email: String) = work(key = SEND, onError = { ProfileFailed }, policy = WorkPolicy.KeepExisting) {
    ports.send(name, email)
    ProfileSent
}
```

`KeepExisting` ignores the new start even when it carries other parameters. A reload with a new filter under `KeepExisting` shows the answer for the old filter, so anything that depends on input takes `Latest`. `KeepExisting` also ignores a start while an earlier run waits for the screen to come back, see [Streams](Streams).

## Cancellation

A decision cancels works by their keys. A blank query in the search cancels the request that still runs:

```kotlin
Decision(state = state.copy(query = "", results = Load.Loaded(emptyList())), cancel = SEARCH)
```

- `cancel` takes one key, `cancels` a list. A key with nothing running is fine: the runtime skips it.
- A cancel stops every run of the key, the runs of `Parallel` too.
- A cancel goes before a start in the same decision, so `cancel = LOAD` together with `work = works.load()` restarts the load. Under `Latest` the start alone does the same.
- The end of the host cancels every work: the view model is cleared, or the screen of `rememberCapsa` leaves the composition for good.

### Stale answers

A cancelled request may still answer. Its signal may already wait in the queue, or the answer may arrive between the cancel and the next fact. The runtime remembers the runs it cancelled and drops their signals before any reaction sees them. So a late answer for “ca” never replaces the results for “cat”, and the capability needs no request ids and no checks against the current query.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/stale-signal-dark.svg">
  <img alt="WorkPolicy.Latest: the query “cat” cancels the work for “ca”. The cancelled request still answers late, and the runtime drops that answer, so the slice keeps the results for “cat”" src="https://raw.githubusercontent.com/MairwunNx/Capsa/master/docs/images/stale-signal-light.svg">
</picture>

The journal shows a dropped signal as `search: drop signal ResultsLoaded(…) from cancelled work "search"`, and a test sees it as `WorkEvent.Dropped`, see [Testing](Testing).

### A cancel doesn’t undo the request

A cancel stops the coroutine of the work. A request that has already reached the server ran there anyway: the like may be saved, the form may be sent. Capsa only makes sure that its answer doesn’t reach the slice.

So send requests that survive a cancel. The like of the demo sends the state it wants, `setLiked(true)`, not a toggle. When a second tap cancels the first request, the server still ends with the last state. A request that must never run twice, such as a payment, needs an idempotency key that the server checks.

## The order of works

A decision may start several works. They start in the order of the decision, `work` first and then the list `works`. Then they run concurrently, and their answers come in the order they finish. Don’t rely on the order of the answers.

### One after another

When a work needs the result of another, start it in the reaction to the other’s answer. This weather tile first finds the city and then loads the temperature there:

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

### Together, with one answer

When the screen needs two answers at once, ask for both inside one work with `async`:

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

The two requests run side by side and end in one signal. When one of them fails, `coroutineScope` cancels the other, and `onError` gets one error. Two separate works would bring two answers and a slice that is half loaded in between. When the two parts of the screen load and fail on their own, as the tiles of the dashboard do, keep them in two capabilities instead.

## Read next

[Streams](Streams) keeps a subscription running and pauses it while nobody sees the screen. [Debounce and retries](Debounce-and-retries) waits before a request and repeats a failed one. [Testing](Testing) checks works on virtual time. The CSA wiki explains why works are data in [Work as data](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Work-as-data).
