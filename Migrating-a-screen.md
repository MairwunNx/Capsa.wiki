# Migrating a screen

You don’t have to rewrite an app to try Capsa. Move one screen: its logic goes into capabilities, its UI stays as it is, and the old screen keeps working next to the new one until you switch it off. This page moves a search screen from MVVM, step by step.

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

<sub>The search of the demo app: the screen this page ends with. Click a video to watch it in full size.</sub>

## The screen before

A search field and a list of fruits. The view model waits for a pause in typing, cancels the old request by hand, and shows a spinner or an error:

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

interface FruitRepository {
    suspend fun search(query: String): List<String>
}

data class SearchUiState(
    val query: String = "",
    val loading: Boolean = false,
    val results: List<String> = emptyList(),
    val error: Boolean = false,
)

class OldSearchViewModel(private val repository: FruitRepository) : ViewModel() {
    private val _state = MutableStateFlow(SearchUiState())
    val state: StateFlow<SearchUiState> = _state.asStateFlow()

    private var job: Job? = null

    fun onQueryChanged(query: String) {
        job?.cancel()
        if (query.isBlank()) {
            _state.value = SearchUiState(query = query)
            return
        }
        _state.update { it.copy(query = query, loading = true, error = false) }
        job = viewModelScope.launch {
            delay(300)
            try {
                val items = repository.search(query)
                _state.update { it.copy(loading = false, results = items) }
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                _state.update { it.copy(loading = false, error = true) }
            }
        }
    }
}
```

The screen reads `state` and calls `onQueryChanged`. Those two members are all the UI knows, and the migration keeps them.

## 1. Find the capabilities

Read the view model and write down three lists: what the user does, what the code waits for, and what state it keeps. Then map each line:

| In the view model | In Capsa |
|---|---|
| A method the UI calls: a click, a typed letter, pull to refresh | An `Intent` of the capability that owns the scenario |
| A request, a flow, a timer, a `Job` with manual cancelling | A `work` or a `stream` with a key. Its answer is a `Signal` of the same capability |
| `try`/`catch` around a request | `onError` of the work, a signal, and a field in the slice |
| Loading in `init` | The `bootstrap` of the capability |
| Fields of the state that one scenario changes | The slice of that capability |
| Navigation, a snackbar, analytics | An `Effect` |
| Formatting, texts, resources | A projection |
| A repository or a use case | A port |

A capability is one scenario that the user would name: “the search”, “the like”, “the weather tile”. Scenarios with their own state and their own loading become separate capabilities. One click that changes several parts of the screen gets one owner, and the owner tells the others with its own signal, as [Communication](Communication) shows.

The search has one scenario: type a query, see the fruits. So it gets one capability.

## 2. Write the facts

The user types, and the request answers or fails. One intent and two signals, each under the sealed interface of the capability:

```kotlin
sealed interface SearchIntent : Intent
data class QueryChanged(val text: String) : SearchIntent

sealed interface SearchSignal : Signal
data class ResultsLoaded(val items: List<String>) : SearchSignal
data object SearchFailed : SearchSignal
```

## 3. Move the state into a slice

`SearchUiState` holds two flags and a list that can contradict each other: `loading` and `error` both `true`, or stale results next to an error. The slice keeps what the data means, and `Load` holds one of three cases:

```kotlin
data class SearchSlice(val query: String = "", val results: Load<List<String>> = Load.Loaded(emptyList()))
```

The slice holds no text and no resources. What the screen shows is a projection’s job, in step 5.

## 4. Move the async code into a work

The `Job`, `job?.cancel()`, `delay(300)`, and the `try`/`catch` turn into one work. The runtime cancels the old request when a new one starts with the same key, waits for the pause with `debounce`, and drops an answer that comes too late:

```kotlin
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

The repository stays where it is. The capability gets it through a port, `class SearchPorts(val search: suspend (query: String) -> List<String>)`, and the host fills the port with `repository::search`. [Ports and wiring](Ports-and-wiring) explains why the capability doesn’t see the repository itself.

This is the whole search of the demo. [Work and cancellation](Work-and-cancellation) and [Debounce and retries](Debounce-and-retries) explain each argument of `work`.

## 5. A host with the old members

The new view model installs the capability and gives the UI the same `state` and `onQueryChanged` as the old one. A projection turns the slice into the old `SearchUiState`, so the composables don’t change:

```kotlin
import com.mairwunnx.capsa.Load
import com.mairwunnx.capsa.mapState
import com.mairwunnx.capsa.viewmodel.CapsaViewModel
import kotlinx.coroutines.flow.StateFlow

class SearchViewModel(repository: FruitRepository) : CapsaViewModel() {
    private val search = install(search(SearchPorts(repository::search)))

    val state: StateFlow<SearchUiState> = search.mapState(capsaScope) { it.toUiState() }

    fun onQueryChanged(query: String) = send(QueryChanged(query))
}

fun SearchSlice.toUiState(): SearchUiState = SearchUiState(
    query = query,
    loading = results is Load.Loading,
    results = (results as? Load.Loaded)?.value.orEmpty(),
    error = results is Load.Failed,
)
```

The logic moved, and the UI didn’t: the smallest step, and the safest one. Later you can give the screen a model of its own, or move it to `rememberCapsa` and drop the view model. [Hosting](Hosting) compares the hosts, and [Projections](Projections) shows where a bigger mapper lives.

## 6. Keep the old screen next to it

Both view models give the UI the same members, so one switch picks the screen. Take it from the way your project already turns features on: a remote flag, a build flag, a setting for testers.

```kotlin
@Composable
fun SearchRoute(repository: FruitRepository, capsa: Boolean) {
    if (capsa) {
        val viewModel = viewModel { SearchViewModel(repository) }
        val state by viewModel.state.collectAsStateWithLifecycle()
        SearchContent(state, onQueryChanged = viewModel::onQueryChanged)
    } else {
        val viewModel = viewModel { OldSearchViewModel(repository) }
        val state by viewModel.state.collectAsStateWithLifecycle()
        SearchContent(state, onQueryChanged = viewModel::onQueryChanged)
    }
}
```

The flag turns the new screen on for a part of the users and back off in a minute if something goes wrong. Nothing else in the app knows which one runs.

## 7. Test the behaviour

The old screen had no test without a device, or a test full of dispatchers. The capability gets a test on the harness, with a fake port and a virtual clock:

```kotlin
@Test
fun `fast typing sends one request after the pause`() = runTest {
    val queries = mutableListOf<String>()
    val search = inCapabilityScope { search(SearchPorts { query -> queries += query; listOf("Apple") }) }
    val harness = capsaHarness(search)

    harness.append(QueryChanged("a"))
    harness.append(QueryChanged("app"))
    harness.advanceTimeBy(300.milliseconds)

    assertEquals(listOf("app"), queries)
}
```

The projection gets a plain test: the new screen must show what the old one showed.

```kotlin
@Test
fun `the new screen shows the same model as the old one`() {
    assertEquals(SearchUiState(query = "app", loading = true), SearchSlice(query = "app", results = Load.Loading).toUiState())
    assertEquals(SearchUiState(query = "app", results = listOf("Apple")), SearchSlice(query = "app", results = Load.Loaded(listOf("Apple"))).toUiState())
    assertEquals(SearchUiState(query = "app", error = true), SearchSlice(query = "app", results = Load.Failed).toUiState())
    assertEquals(SearchUiState(), SearchSlice().toUiState())
}
```

Write a test for every method the old view model had. [Testing](Testing) shows the rest of the harness.

## 8. Remove the old screen

When the new screen has run for everyone long enough, delete `OldSearchViewModel` and the switch. If the composables were waiting for it, give the screen its own model now: the projection is the only place that changes.

## Differences to look for

The migration keeps the behaviour, but the old code sometimes had a bug that the user saw as a feature. Look for these while you move a screen, and decide each one on purpose:

- **A stale answer.** The old code could show the results of an older query when a request ignored its cancellation. The runtime drops such an answer.
- **An error after a cancel.** Old code that catches every `Exception` may show an error for a cancelled request. `onError` never sees a cancellation.
- **Loading in `init`.** It ran once per view model. A `bootstrap` runs once too, and after the death of the process it gets the restored slice.
- **Analytics.** Match each event of the old screen to the intent that sends it now.

## Let an agent do it

The `capsa-migrate` command does these steps for you: it reads the screen, shows the plan with the capabilities, writes the code and the tests, and leaves the old screen next to the new one behind a switch. It lists the bugs it found in the old code and fixes none of them without asking.

```text
/capsa:capsa-migrate the search screen in :feature:search, depth A, CapsaViewModel, keep the layout
```

[AI agents](AI-agents) installs the command and shows how each harness calls it.

## Read next

[Capabilities and slices](Capabilities-and-slices) covers what a capability can do beyond the search. The CSA wiki explains how to split a screen in [Boundaries](https://github.com/MairwunNx/Capability-Slice-Architecture/wiki/Boundaries).
